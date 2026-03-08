**功能**：显示打开的文件（list open files），可用于查看进程、端口等。
**语法格式**：`lsof [选项]`

## 常用选项

- `-i`：显示网络文件
- `-p <PID>`：显示指定进程
- `-u <用户>`：显示指定用户的文件
- `-c <命令>`：显示指定命令的文件
- `+D <目录>`：显示目录下所有打开的文件
- `-t`：只显示 PID

## 示例

```bash
# 查看端口占用
lsof -i :8080
lsof -i TCP:8080

# 查看进程打开的文件
lsof -p 1234

# 查看用户打开的文件
lsof -u username

# 查看命令打开的文件
lsof -c nginx

# 查看网络连接
lsof -i
lsof -i TCP
lsof -i UDP

# 查看目录下的所有文件
lsof +D /var/log

# 查找谁在使用文件
lsof /var/log/syslog

# 列出所有网络进程
lsof -i -P -n

# 查看监听端口
lsof -i -sTCP:LISTEN

# 强制杀死占用文件的进程
lsof -t /path/to/file | xargs kill -9
```
