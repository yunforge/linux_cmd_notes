# Linux `command` 命令速查笔记

## 简介

`command` 是 Bash 等 POSIX  shell的内置命令，用于**绕过 shell 函数和别名**，直接执行指定的命令。当系统中存在与命令同名的函数或别名时，使用 `command` 可以确保调用的是原始命令本身。

## 常用参数

| 参数 | 说明 |
|------|------|
| `-p` | 使用系统默认的 `PATH` 环境变量查找命令，不受当前 `PATH` 设置影响 |
| `-v` | 仅打印命令的路径或定义，不实际执行（常用于判断命令是否可用） |
| `-V` | 详细模式，打印命令的类型（如 builtin、alias、function 等） |

## 使用示例

### 1. 绕过函数执行实际命令

假设存在同名函数 `ls`：

```bash
ls() {
    echo "这是一个 ls 函数"
}
```

使用 `command` 调用真实的 `ls`：

```bash
command ls -la
```

### 2. 使用默认 PATH 查找命令

使用 `-p` 选项确保在系统默认 `PATH` 中查找：

```bash
command -p ls
```

### 3. 检查命令是否存在

使用 `-v` 参数仅判断命令是否可用（不执行）：

```bash
command -v git
# 输出：/usr/bin/git

command -v notexist
# 无输出（命令不存在）
```

### 4. 获取命令类型信息

使用 `-V` 参数查看命令的详细类型：

```bash
command -V ls
# 输出：ls is a shell function

command -V command
# 输出：command is a shell builtin
```

### 5. 在脚本中确保调用原生命令

```bash
#!/bin/bash
# 强制使用系统原生的 rm，避免自定义函数干扰
alias rm='rm -i'

# 删除文件（实际调用 /bin/rm）
command rm /path/to/file
```

### 6. 查找命令的完整路径

```bash
command -v python3
# 输出：/usr/bin/python3
```

## 注意事项

- `command` 是 shell **内置命令**，并非独立可执行文件，不同 shell 的行为可能略有差异
- `-v` 和 `-V` 参数仅用于查询，不会真正执行命令，适合在条件判断中使用
- `-p` 参数使用硬编码的默认 `PATH`（通常为 `/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`），不受用户自定义 `PATH` 影响
- 若命令不存在且使用 `-v`，返回状态为非零（失败）；使用 `-V` 则无输出