## 简介

GDB (GNU Debugger) 是 GNU 项目提供的强大命令行调试工具，主要用于调试 C、C++、Go 等编译型语言的程序。它支持设置断点、单步执行、查看变量值、修改变量、调用堆栈分析等功能。

## 常用参数

| 参数 | 说明 |
|------|------|
| `-q` | 安静模式，减少启动信息输出 |
| `-batch` | 批处理模式，执行完命令后退出 |
| `-ex` | 执行指定的 GDB 命令 |
| `-args` | 将后续参数作为程序参数传递 |
| `-tui` | 启用 TUI 文本界面模式 |
| `-nx` | 不执行初始化文件 (.gdbinit) |

## 常用命令

### 启动与退出

```bash
gdb ./program           # 启动调试程序
gdb ./program core      # 调试程序崩溃产生的 core 文件
gdb ./program 12345     # 附加到运行中的进程
quit / q                # 退出 GDB
```

### 断点管理

```bash
break main              # 在 main 函数入口设置断点
break file.c:20         # 在指定文件和行号设置断点
break *0x400520         # 在指定内存地址设置断点
info breakpoints        # 查看所有断点
delete 1                # 删除编号为 1 的断点
disable 1               # 禁用编号为 1 的断点
enable 1                # 启用编号为 1 的断点
```

### 程序执行

```bash
run / r                # 运行程序（可带参数）
continue / c           # 继续运行到下一个断点
next / n               # 单步执行（不进入函数）
step / s               # 单步执行（进入函数）
until / u              # 运行到指定行或循环结束
finish                 # 运行到当前函数返回
```

### 变量与内存

```bash
print var              # 打印变量值
print /x var           # 以十六进制格式打印变量
print *array@10        # 打印数组前 10 个元素
display var            # 每次暂停时自动显示变量
undisplay 1            # 取消自动显示
set var = 10           # 修改变量值
x/20x &var             # 查看变量内存（20 个十六进制字节）
```

### 调用栈

```bash
backtrace / bt         # 显示调用栈
frame 1                # 切换到栈帧 1
info locals            # 显示当前栈帧的局部变量
info args              # 显示当前函数的参数
```

### 其他常用命令

```bash
list / l               # 显示源代码
list 10,20             # 显示第 10-20 行
info threads           # 查看所有线程
thread 2               # 切换到线程 2
info registers         # 查看寄存器值
```

## 示例

### 示例 1：基本调试流程

```bash
# 编译时需加 -g 选项生成调试信息
gcc -g -o myprog myprog.c

# 启动 GDB
gdb ./myprog

# 设置断点并运行
(gdb) break main
(gdb) run
(gdb) next
(gdb) print variable_name
```

### 示例 2：带参数调试程序

```bash
gdb --args ./program --input file.txt --verbose
(gdb) run
```

或使用：

```bash
gdb ./program
(gdb) set args --input file.txt --verbose
(gdb) run
```

### 示例 3：调试崩溃产生的 Core 文件

```bash
# 程序崩溃后生成 core 文件
ulimit -c unlimited    # 启用 core 文件生成
./program              # 运行程序导致崩溃
ls core.*              # 查看 core 文件

# 调试 core 文件
gdb ./program core.12345
(gdb) bt               # 查看崩溃时的调用栈
```

### 示例 4：条件断点与断点命令

```bash
# 设置条件断点
break main if count > 10

# 设置断点命令（断点触发时自动执行）
break main
commands 1
    silent
    print count
    continue
end
```

### 示例 5：使用 GDB 批处理模式

```bash
# 创建命令脚本
cat > gdb_cmds.txt << EOF
set pagination off
break main
run
next 5
print result
quit
EOF

# 执行批处理
gdb -batch -x gdb_cmds.txt ./program
```

### 示例 6：附加到正在运行的进程

```bash
# 查找进程 ID
ps aux | grep program

# 附加到进程
gdb ./program 12345

# 调试完成后detach
detach
quit
```

## 注意事项

1. **调试信息**：编译时必须添加 `-g` 选项，否则无法查看源码和变量信息。

2. **优化问题**：使用 `-O2` 或更高优化级别编译时，调试可能出现变量被优化掉、代码顺序改变等情况，建议使用 `-O0` 调试。

3. **Core 文件**：调试 core 文件时需要确保对应的可执行文件和 core 文件版本匹配。

4. **权限**：附加到其他进程可能需要 root 权限（使用 `sudo gdb`）。

5. **TUI 模式**：可以使用 `gdb -tui` 或在 GDB 内输入 `tui enable` 启用图形化源码视图。

6. **初始化文件**：GDB 会读取 home 目录下的 `.gdbinit` 文件，可在其中定义自定义命令或设置。
