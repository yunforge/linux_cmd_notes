`ssh`：用于连接远程 SSH 服务端、执行命令、传输数据、做端口转发。

```bash
ssh [选项] [用户@]主机 [远程命令]
# 登录远程主机
ssh alice@192.168.1.10
# 指定端口
ssh -p 22 alice@192.168.1.10
# 远程执行命令
ssh alice@192.168.1.10 "uptime" # 立即执行 uptime，然后退出
# 使用密钥登录
ssh -i ~/.ssh/id_ed25519 user@----------
# 通过跳板机
ssh -J user@jump.example.com user@target.example.com
```
