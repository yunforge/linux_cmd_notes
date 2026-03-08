**功能**：显示当前进程的快照信息。
**语法格式**：`ps [选项]`

## 常用选项

- `-e`：显示所有进程
- `-f`：全格式显示
- `-l`：长格式显示
- `-a`：显示终端相关进程
- `-u`：显示用户导向的信息
- `-x`：显示无终端进程
- `-p <PID>`：显示指定进程
- `--sort <字段>`：排序

## 常用组合

```bash
# 查看所有进程
ps -ef
ps aux

# 查看自己的进程
ps -u $(whoami)

# 查看特定进程
ps -ef | grep nginx

# 按 CPU/内存排序
ps aux --sort=-%cpu
ps aux --sort=-%mem

# 查看进程树
ps -ef --forest

# 查看线程
ps -eLf

# 查看进程详细信息
ps -fp <PID>
```

## 输出字段说明

| 字段 | 说明 |
| ------ | ------ |
| PID | 进程ID |
| PPID | 父进程ID |
| USER | 所属用户 |
| %CPU | CPU占用 |
| %MEM | 内存占用 |
| VSZ | 虚拟内存 |
| RSS | 实际内存 |
| TTY | 终端 |
| STAT | 进程状态 |
| TIME | CPU时间 |
| COMMAND | 命令 |

## 进程状态

- R：运行中
- S：睡眠
- D：不可中断
- Z：僵尸
- T：停止

## 示例

```bash
# 查找占用最高内存的进程
ps aux --sort=-%mem | head -10

# 查找特定端口的进程
lsof -i :8080

# 查找进程
pgrep nginx

# 杀死进程
kill <PID>
pkill nginx

# 查看某个用户的进程
ps -u www-data
```
