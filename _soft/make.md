---
name: make 编译一切
---

```make 里面的操作如果不想打印出来

用@

``````make
@mkdir -p ../obj
```

 开发必备的编译参数与工程措施

ASAN 只是"运行时体检"的一环。下面按**优先级**分层列出，越靠前越该默认打开。

* * *

## 一、警告：立刻打开，成本几乎为零

```make
CFLAGS += -Wall -Wextra -Wpedantic
CFLAGS += -Wshadow              \# 变量遮蔽（外层同名变量被内层覆盖）
CFLAGS += -Wconversion          \# 隐式类型收窄（double→int 之类）
CFLAGS += -Wsign-conversion     \# 有符号/无符号混用
CFLAGS += -Wcast-qual           \# 去掉 const 的强制转换
CFLAGS += -Wcast-align          \# 对齐不安全的指针转换
CFLAGS += -Wstrict-prototypes   \# 函数声明必须写参数
CFLAGS += -Wmissing-prototypes  \# 全局函数要有原型
CFLAGS += -Wold-style-definition
CFLAGS += -Wpointer-arith       \# void\* 上的算术
CFLAGS += -Wwrite-strings       \# 字符串字面量赋给 char\*
CFLAGS += -Wformat\=2            \# printf 格式串更严格
CFLAGS += -Wundef               \# #if 里未定义宏警告
CFLAGS += -Wredundant-decls
CFLAGS += -Wnested-externs
CFLAGS += -Werror               \# 把警告当错误（可选，视项目成熟度）
```

**RTKLIB 这种老代码**：第一次加 `-Wconversion -Wsign-conversion` 会喷几千条，可以先不加，逐步收敛。但 `-Wall -Wextra` 是底线。

## 二、运行时检测：按需组合

### 1\. ASAN（你已经有了）

```make
CFLAGS  += -fsanitize\=address -fno-omit-frame-pointer
LDFLAGS += -fsanitize\=address
```

抓：堆/栈越界、use-after-free、double-free、内存泄漏。

### 2\. UBSan（强烈推荐，尤其数学密集型代码）

```make
CFLAGS  += -fsanitize\=undefined -fno-sanitize-recover\=all
LDFLAGS += -fsanitize\=undefined
```

抓：

-   有符号整数溢出（**C 里这是 UB，优化器会做奇怪的事**）
-   移位超过位宽
-   除零（整数）
-   NULL 解引用（**和你之前的 `$rip=0` 直接相关**）
-   数组下标越界（只对已知大小的数组）
-   对齐错误
-   `float` 转 `int` 溢出

**RTKLIB 场景**：坐标计算、数组索引、位运算多，UBSan 能抓到很多 ASAN 抓不到的静默错误。

### 3\. MSan（MemorySanitizer，需要所有依赖也插桩）

```make
CFLAGS  += -fsanitize\=memory -fno-omit-frame-pointer -fsanitize-memory-track-origins
LDFLAGS += -fsanitize\=memory
```

抓：**使用未初始化内存**（ASAN 抓不到）。  
代价：**所有链接的库（libc、libopenblas、libgfortran）都要用 MSan 重新编**，实际很难，除非你只用纯 C 标准库。

**折中**：用 Valgrind 代替。

### 4\. TSan（ThreadSanitizer，多线程项目）

```make
CFLAGS  += -fsanitize\=thread
LDFLAGS += -fsanitize\=thread
```

抓：数据竞争、死锁。RTKLIB 单线程，用不上。

### 5\. ASAN + UBSan 一起开（推荐默认）

```make
CFLAGS  += -fsanitize\=address,undefined -fno-sanitize-recover\=all -fno-omit-frame-pointer
LDFLAGS += -fsanitize\=address,undefined
```

两者兼容，一起抓最全。**这就是你日常开发该用的组合**。

* * *

## 三、调试信息与优化等级

| 用途  | 编译参数 |
| --- | --- |
| 调试  | `-O0 -g3 -ggdb` |
| 发布前的最后一轮测 | `-O2 -g -DNDEBUG` |
| 性能测试 | `-O2 -march=native -flto` |

**`-g3` 比 `-g` 多包含宏定义信息**，GDB 里可以用 `macro expand` 展开宏。`-ggdb` 生成 GDB 专用扩展。

**调试时务必 `-fno-omit-frame-pointer`**，否则 backtrace 链条会断（你之前遇到 `#0 #1 都是 0x0` 就是这个原因之一）。

* * *

## 四、静态分析：不运行也能抓 bug

### 1\. GCC `-fanalyzer`

```make
CFLAGS += -fanalyzer
```

GCC 10+ 内置的静态分析器，能抓：

-   内存泄漏、double-free
-   NULL 解引用
-   使用未初始化变量
-   文件描述符泄漏

**代价**：编译慢 3~10 倍，只在大改动后跑一次。

### 2\. Clang Static Analyzer

```bash
scan-build make
```

比 GCC `-fanalyzer` 更深，能跨函数分析。CI 里跑很值。

### 3\. cppcheck

```bash
cppcheck \--enable\=all \--inconclusive \--std\=c11 src/
```

独立于编译器，能抓编译器不报的：数组越界、空指针、资源泄漏、未使用变量。

### 4\. clang-tidy

```bash
clang-tidy src/\*.c -- \-Iinclude
```

可配置检查项，能自动修复一部分。适合逐步现代化老代码。

* * *

## 五、工程习惯：比参数更重要

### 1\. 所有 malloc/free 成对，且遵循 `goto cleanup`

```c
int func(void) {
    int ret \= \-1;
    type1 \*a \= NULL;
    type2 \*b \= NULL;
    a \= malloc(...); if (!a) goto done;
    b \= malloc(...); if (!b) goto done;
    /\* ... 主体逻辑 ... \*/
    ret \= 0;
done:
    free(b);
    free(a);
    return ret;
}
```

你之前的 `scan_file` 泄漏就是因为**在循环里重复 `init_rtcm` 却没 `free_rtcm`**，这正是 `goto cleanup` 能避免的。

### 2\. 用 `calloc` 替代 `malloc` + `memset`

```c
/\* 不好 \*/
ptr \= malloc(n \* sizeof(\*ptr));
memset(ptr, 0, n \* sizeof(\*ptr));
/\* 好 \*/
ptr \= calloc(n, sizeof(\*ptr));
```

`calloc` 顺便抓整数溢出（`n * sizeof` 溢出时返回 NULL）。

### 3\. 所有裸数组索引加断言

```c
#include <assert.h>
````

# C 开发必备的编译参数与工程措施

ASAN 只是"运行时体检"的一环。下面按**优先级**分层列出，越靠前越该默认打开。

* * *

## 一、警告：立刻打开，成本几乎为零

```make
CFLAGS += -Wall -Wextra -Wpedantic
CFLAGS += -Wshadow              \# 变量遮蔽（外层同名变量被内层覆盖）
CFLAGS += -Wconversion          \# 隐式类型收窄（double→int 之类）
CFLAGS += -Wsign-conversion     \# 有符号/无符号混用
CFLAGS += -Wcast-qual           \# 去掉 const 的强制转换
CFLAGS += -Wcast-align          \# 对齐不安全的指针转换
CFLAGS += -Wstrict-prototypes   \# 函数声明必须写参数
CFLAGS += -Wmissing-prototypes  \# 全局函数要有原型
CFLAGS += -Wold-style-definition
CFLAGS += -Wpointer-arith       \# void\* 上的算术
CFLAGS += -Wwrite-strings       \# 字符串字面量赋给 char\*
CFLAGS += -Wformat\=2            \# printf 格式串更严格
CFLAGS += -Wundef               \# #if 里未定义宏警告
CFLAGS += -Wredundant-decls
CFLAGS += -Wnested-externs
CFLAGS += -Werror               \# 把警告当错误（可选，视项目成熟度）
```

**RTKLIB 这种老代码**：第一次加 `-Wconversion -Wsign-conversion` 会喷几千条，可以先不加，逐步收敛。但 `-Wall -Wextra` 是底线。

* * *

## 二、运行时检测：按需组合

### 1\. ASAN（你已经有了）

```make
CFLAGS  += -fsanitize\=address -fno-omit-frame-pointer
LDFLAGS += -fsanitize\=address
```

抓：堆/栈越界、use-after-free、double-free、内存泄漏。

### 2\. UBSan（强烈推荐，尤其数学密集型代码）

```make
CFLAGS  += -fsanitize\=undefined -fno-sanitize-recover\=all
LDFLAGS += -fsanitize\=undefined
```

抓：

-   有符号整数溢出（**C 里这是 UB，优化器会做奇怪的事**）
-   移位超过位宽
-   除零（整数）
-   NULL 解引用（**和你之前的 `$rip=0` 直接相关**）
-   数组下标越界（只对已知大小的数组）
-   对齐错误
-   `float` 转 `int` 溢出

**RTKLIB 场景**：坐标计算、数组索引、位运算多，UBSan 能抓到很多 ASAN 抓不到的静默错误。

### 3\. MSan（MemorySanitizer，需要所有依赖也插桩）

makefile

复制

下载

CFLAGS  += -fsanitize\=memory -fno-omit-frame-pointer -fsanitize-memory-track-origins
LDFLAGS += -fsanitize\=memory

抓：**使用未初始化内存**（ASAN 抓不到）。  
代价：**所有链接的库（libc、libopenblas、libgfortran）都要用 MSan 重新编**，实际很难，除非你只用纯 C 标准库。

**折中**：用 Valgrind 代替。

### 4\. TSan（ThreadSanitizer，多线程项目）

makefile

复制

下载

CFLAGS  += -fsanitize\=thread
LDFLAGS += -fsanitize\=thread

抓：数据竞争、死锁。RTKLIB 单线程，用不上。

### 5\. ASAN + UBSan 一起开（推荐默认）

makefile

复制

下载

CFLAGS  += -fsanitize\=address,undefined -fno-sanitize-recover\=all -fno-omit-frame-pointer
LDFLAGS += -fsanitize\=address,undefined

两者兼容，一起抓最全。**这就是你日常开发该用的组合**。

* * *

## 三、调试信息与优化等级

| 用途  | 编译参数 |
| --- | --- |
| 调试  | `-O0 -g3 -ggdb` |
| 发布前的最后一轮测 | `-O2 -g -DNDEBUG` |
| 性能测试 | `-O2 -march=native -flto` |

**`-g3` 比 `-g` 多包含宏定义信息**，GDB 里可以用 `macro expand` 展开宏。`-ggdb` 生成 GDB 专用扩展。

**调试时务必 `-fno-omit-frame-pointer`**，否则 backtrace 链条会断（你之前遇到 `#0 #1 都是 0x0` 就是这个原因之一）。

* * *

## 四、静态分析：不运行也能抓 bug

### 1\. GCC `-fanalyzer`

makefile

复制

下载

CFLAGS += -fanalyzer

GCC 10+ 内置的静态分析器，能抓：

-   内存泄漏、double-free
-   NULL 解引用
-   使用未初始化变量
-   文件描述符泄漏

**代价**：编译慢 3~10 倍，只在大改动后跑一次。

### 2\. Clang Static Analyzer

bash

复制

下载

scan-build make

比 GCC `-fanalyzer` 更深，能跨函数分析。CI 里跑很值。

### 3\. cppcheck

bash

复制

下载

cppcheck \--enable\=all \--inconclusive \--std\=c11 src/

独立于编译器，能抓编译器不报的：数组越界、空指针、资源泄漏、未使用变量。

### 4\. clang-tidy

bash

复制

下载

clang-tidy src/\*.c -- \-Iinclude

可配置检查项，能自动修复一部分。适合逐步现代化老代码。

* * *

## 五、工程习惯：比参数更重要

### 1\. 所有 malloc/free 成对，且遵循 `goto cleanup`

c

复制

下载

int func(void) {
    int ret \= \-1;
    type1 \*a \= NULL;
    type2 \*b \= NULL;
    a \= malloc(...); if (!a) goto done;
    b \= malloc(...); if (!b) goto done;
    /\* ... 主体逻辑 ... \*/
    ret \= 0;
done:
    free(b);
    free(a);
    return ret;
}

你之前的 `scan_file` 泄漏就是因为**在循环里重复 `init_rtcm` 却没 `free_rtcm`**，这正是 `goto cleanup` 能避免的。

### 2\. 用 `calloc` 替代 `malloc` + `memset`

c

复制

下载

/\* 不好 \*/
ptr \= malloc(n \* sizeof(\*ptr));
memset(ptr, 0, n \* sizeof(\*ptr));
/\* 好 \*/
ptr \= calloc(n, sizeof(\*ptr));

`calloc` 顺便抓整数溢出（`n * sizeof` 溢出时返回 NULL）。

### 3\. 所有裸数组索引加断言

c

复制

下载

#include <assert.h>
void setobs(obs\_t \*obs, int i, obsd\_t d) {
    assert(i \>= 0 && i < obs\->n);
    obs\->data\[i\] \= d;
}

配合 `-DNDEBUG` 发布时自动去掉。开发时第一时间抓越界。

### 4\. 编译期断言（C11）

c

复制

下载

#include <assert.h>
static\_assert(sizeof(ephsum\_t) \== 224, "ephsum\_t size changed");

结构体大小、偏移一旦被误改，编译期就报错。

### 5\. `restrict`、`const` 用起来

c

复制

下载

void matmul(const double \* restrict A,
            const double \* restrict B,
                  double \* restrict C, int n);

-   `const` 让编译器优化，也让调用者知道你不会改；
-   `restrict` 允许向量化；
-   二者配合 ASAN/UBSan 通常不冲突。

### 6\. 边界检查：`__builtin_object_size` / `_FORTIFY_SOURCE`

makefile

复制

下载

CFLAGS += -D\_FORTIFY\_SOURCE\=2 -O2

在 `-O2` 下，glibc 会用 `__memcpy_chk` 等替换 `memcpy`，长度非法时直接 abort。这是**运行时的第二道防线**（ASAN 之外）。

### 7\. 整数溢出检查（GCC/Clang 内置）

c

复制

下载

int a, b, result;
if (\_\_builtin\_add\_overflow(a, b, &result)) {
    /\* 溢出处理 \*/
}

比手写 `if (a > INT_MAX - b)` 更可靠。

* * *

## 六、推荐的一套 Makefile 配置

### 开发模式（默认）

makefile

复制

下载

CC      \= gcc
CFLAGS  \= -std\=c11 -O0 -g3 -ggdb -fno-omit-frame-pointer
CFLAGS += -Wall -Wextra -Wpedantic
CFLAGS += -Wshadow -Wpointer-arith -Wcast-qual -Wwrite-strings
CFLAGS += -Wstrict-prototypes -Wmissing-prototypes
CFLAGS += -Wformat\=2 -Wundef
CFLAGS += -fsanitize\=address,undefined -fno-sanitize-recover\=all
CFLAGS += -D\_FORTIFY\_SOURCE\=2
CFLAGS += -I$(SRC)
LDFLAGS \= -fsanitize\=address,undefined
LDLIBS  \= -lm -lopenblas

### 发布模式

makefile

复制

下载

CFLAGS  \= -std\=c11 -O2 -g -DNDEBUG
CFLAGS += -Wall -Wextra
CFLAGS += -D\_FORTIFY\_SOURCE\=2 -fstack-protector-strong
CFLAGS += -fPIE
LDFLAGS \= -pie -Wl,-z,relro,-z,now

`-fstack-protector-strong` + `-D_FORTIFY_SOURCE=2` + `-fPIE -pie -Wl,-z,relro,-z,now` 是 Linux 上发布的**基本加固**，能挡住相当一部分栈溢出和 ROP 攻击。


### 通过 `make BUILD=debug|release` 切换

makefile

复制

下载

ifeq ($(BUILD),debug)
    CFLAGS += -O0 -g3 -fsanitize\=address,undefined -fno-omit-frame-pointer
    LDFLAGS += -fsanitize\=address,undefined
else
    CFLAGS += -O2 -g -DNDEBUG
    CFLAGS += -D\_FORTIFY\_SOURCE\=2 -fstack-protector-strong
    LDFLAGS += -fstack-protector-strong
endif

* * *

## 七、工具链层面

### 1\. Valgrind（ASAN 抓不到的场景）

bash

复制

下载

valgrind --leak-check\=full --track-origins\=yes --show-leak-kinds\=all ./prog

ASAN 不能和 GDB 一起用（你已遇到），Valgrind 可以：

-   未初始化内存读
-   更细的 leak 分类（definitely / indirectly / possibly / still reachable）
-   系统调用参数检查

### 2\. strace / ltrace

bash

复制

下载

strace \-f \-e trace\=file,network ./prog
ltrace ./prog

查文件、socket、库调用问题。

### 3\. `gdb` 的 `check` 扩展

gdb

复制

下载

(gdb) set environment MALLOC\_CHECK\_=3     # glibc 检测 double-free
(gdb) set environment MALLOC\_PERTURB\_=42  # 分配时填随机值

`MALLOC_PERTURB_` 能让 use-after-free 更容易暴露。

### 4\. core dump 永久开启

bash

复制

下载

ulimit \-c unlimited
echo "core.%e.%p" | sudo tee /proc/sys/kernel/core\_pattern

配合 `-g`，事后 `gdb ./prog core` 就能回溯。

* * *

## 八、CI 里应该跑的

yaml

复制

下载

\# 伪代码
\- make BUILD=debug              \# 编译
\- make test                     \# 单元测试
\- scan\-build make               \# Clang 静态分析
\- cppcheck \-\-enable=all src/    \# cppcheck
\- make BUILD=debug && ./test    \# ASAN+UBSan 跑测试
\- valgrind ./test               \# Valgrind 跑测试

四层防御：编译警告 → 静态分析 → 运行时 sanitizer → 动态分析。

* * *

## 九、针对你 RTKLIB 场景的优先级

你是 GNSS 计算密集型代码，重点在这几项：

| 优先级 | 措施  | 理由  |
| --- | --- | --- |
| ★★★ | `-Wall -Wextra -Wpedantic` | 老代码基础 |
| ★★★ | ASAN + UBSan | 数组越界、整数溢出最多 |
| ★★★ | `-O0 -g3 -fno-omit-frame-pointer` | 调试必开 |
| ★★☆ | `-fsanitize=undefined` 单独跑一遍 | 抓 ASAN 抓不到的整数溢出 |
| ★★☆ | `-D_FORTIFY_SOURCE=2` | 运行期二道防线 |
| ★★☆ | 断言所有数组索引 | 卫星号、频率号越界高发 |
| ★★☆ | `calloc` 替代 `malloc+memset` | RTKLIB 里到处是 |
| ★☆☆ | `-fanalyzer` | 大改动后跑一次 |
| ★☆☆ | Valgrind | 处理 GDB 里不能跑 ASAN 的场景 |
| ★☆☆ | `-fstack-protector-strong` | 发布版加固 |

* * *

## 一句话总结

**必开三件套**：

makefile

复制

下载

CFLAGS \= -O0 -g3 -fno-omit-frame-pointer \\
         -Wall -Wextra -Wpedantic -Wshadow \\
         -fsanitize\=address,undefined -fno-sanitize-recover\=all \\
         -D\_FORTIFY\_SOURCE\=2
LDFLAGS \= -fsanitize\=address,undefined

**必养三个习惯**：

1.  `malloc/free` 用 `goto cleanup` 统一出口；
2.  数组索引前加 `assert`；
3.  大改动后跑 `scan-build` + `valgrind` 各一遍。

这套组合下来，你之前遇到的 `$rip=0`、栈被写零、Direct leak 这类问题**绝大部分在开发阶段就会自己跳出来**，不需要靠人工排查栈内存。

```bash
# 编译时直接让 GCC 警告超过 1024 字节栈的函数
gcc -fstack-usage -Wstack-usage=1024 ...
```
