# GCC 速查笔记

## 简介

GCC（GNU Compiler Collection）是 GNU 项目的编译器套件，最初意为 GNU C Compiler，现已支持 C、C++、Objective-C、Fortran、Ada、Go 等多种编程语言。Linux 系统中默认为 C/C++ 编译器。

## 常用参数

| 参数 | 说明 |
|------|------|
| `-o <file>` | 指定输出文件名 |
| `-c` | 编译为目标文件（.o），不链接 |
| `-g` | 生成调试信息 |
| `-O0` / `-O1` / `-O2` / `-O3` | 优化级别（0=无，3=最高） |
| `-Wall` | 启用所有常见警告 |
| `-Wextra` | 启用额外警告 |
| `-Werror` | 将警告视为错误 |
| `-I<dir>` | 添加头文件搜索目录 |
| `-L<dir>` | 添加库文件搜索目录 |
| `-l<lib>` | 链接指定库 |
| `-D<macro>` | 定义宏 |
| `-std=<standard>` | 指定 C/C++ 标准（如 c11, c++17） |
| `-m64` / `-m32` | 生成 64 位或 32 位代码 |
| `-shared` | 生成共享库 |
| `-fPIC` | 生成位置无关代码 |
| `-v` | 显示详细编译信息 |

## 示例

### 1. 编译单个 C 源文件

```bash
gcc hello.c -o hello
```

将 `hello.c` 编译为可执行文件 `hello`。

### 2. 编译多个源文件并指定输出

```bash
gcc main.c func1.c func2.c -o program
```

将多个源文件合并编译为单个可执行文件 `program`。

### 3. 生成调试信息

```bash
gcc -g main.c -o main_debug
```

添加 `-g` 参数后生成调试符号，可用 GDB 进行调试。

### 4. 启用警告并优化代码

```bash
gcc -Wall -O2 main.c -o main_opt
```

`-Wall` 启用所有常见警告，`-O2` 进行二级优化（平衡编译速度与运行性能）。

### 5. 链接外部库

```bash
gcc main.c -o main -lm -L/usr/local/lib
```

链接数学库 `libm`，从 `/usr/local/lib` 目录查找库文件。

### 6. 使用 C++ 标准编译

```bash
g++ -std=c++17 -O2 main.cpp -o main
```

使用 C++17 标准编译，`g++` 是 GCC 的 C++ 前端。

### 7. 编译为共享库

```bash
gcc -shared -fPIC -o libfoo.so foo.c
```

生成位置无关的共享库文件，常用于动态链接。

## 注意事项

- **区分 `gcc` 与 `g++`**：`gcc` 用于 C 代码，`g++` 用于 C++ 代码（自动链接 C++ 标准库）
- **库链接顺序**：在 Linux 中，依赖库应放在被依赖文件之后，如 `gcc main.o -lm` 而非 `gcc -lm main.o`
- **头文件与库路径**：使用 `-I` 和 `-L` 指定非标准路径，使用 `-l` 链接时省略 `lib` 前缀和后缀
- **优化级别选择**：开发阶段建议用 `-O0` 便于调试，生产环境使用 `-O2` 或 `-O3` 提升性能
- **跨平台兼容性**：不同系统的默认 C 标准可能不同，建议显式指定 `-std=c11`、`-std=c++17` 等