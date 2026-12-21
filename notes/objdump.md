`objdump`：查看可执行文件、目标文件和库内部结构的工具。

```bash
# 反汇编整个程序，并穿插源码（编译时需带 -g）
objdump -dS ./a.out

# 只反汇编指定函数
objdump -d --disassemble=main ./a.out

# 查看节头表：各节的地址、大小与偏移
objdump -h ./a.out

# 查看符号表
objdump -t ./libfoo.so
```

- `-d`：反汇编可执行代码段。
- `-S`：反汇编时穿插源码，需编译时加 `-g`。
- `-h`：显示节头表。
- `-t`：显示符号表。
