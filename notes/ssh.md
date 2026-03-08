**功能**：远程登录和执行命令的安全Shell。
**语法格式**：`ssh [选项] 用户名@主机名`

## 常用选项

- `-p <端口>`：指定端口（默认22）
- `-i <密钥>`：指定私钥文件
- `-v/-vv/-vvv`：调试模式
- `-Y`：信任 X11转发
- `-X`：启用 X11转发
- `-t`：强制分配伪终端

## 示例

```bash
# 登录远程主机
ssh user@192.168.1.100

# 指定端口
ssh -p 2222 user@host

# 使用指定密钥
ssh -i ~/.ssh/my_key user@host

# 执行远程命令
ssh user@host "ls -la /home"

# 端口转发（本地 8080 -> 远程 80）
ssh -L 8080:localhost:80 user@host

# 远程端口转发（远程 8080 -> 本地 80）
ssh -R 8080:localhost:80 user@host

# 动态端口转发（SOCKS代理）
ssh -D 1080 user@host

# 保持连接
ssh -o ServerAliveInterval=60 user@host

# 跳转跳板机
ssh -J user1@gateway user2@target

# 复制文件
scp file.txt user@host:/path/

# 递归复制目录
scp -r dir/ user@host:/path/

# 保持传输进度
scp -rP 2222 large_file user@host:~
```
