**功能**：终止或发送信号给进程。
**语法格式**：`kill [信号] PID`

## 常用信号

| 信号 | 编号 | 说明 |
| ------ | ------ | ------ |
| SIGTERM | 15 | 正常终止（默认） |
| SIGKILL | 9 | 强制终止 |
| SIGINT | 2 | 中断（Ctrl+C） |
| SIGHUP | 1 | 挂起 |
| SIGSTOP | 19 | 暂停 |

## 示例

```bash
# 终止进程
kill <PID>

# 强制终止
kill -9 <PID>

# 发送其他信号
kill -15 <PID>
kill -TERM <PID>

# 杀死同名进程
pkill nginx

# 按名称杀死（强制）
pkill -9 nginx

# 杀死指定用户的所有进程
pkill -9 -u username

# 杀死终端上的所有进程
pkill -9 -t pts/0

# 查看可用信号
kill -l

# 向进程发送自定义信号
kill -USR1 <PID>
kill -USR2 <PID>

# 优雅重启（向 nginx 发送 HUP 信号）
kill -HUP $(cat nginx.pid)
```
