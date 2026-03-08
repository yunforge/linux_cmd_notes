**功能**：在指定时间后终止进程。
**语法格式**：`timeout 时间 信号 命令`

## 时间格式

- `s`：秒（默认）
- `m`：分钟
- `h`：小时
- `d`：天

## 常用信号

- `TERM`（默认）：发送 SIGTERM
- `KILL`：发送 SIGKILL
- `0`：不发送信号，只检查

## 示例

```bash
# 10秒后终止
timeout 10 ./script.sh

# 1分钟后终止
timeout 1m ./script.sh

# 5秒后强制杀死
timeout -s KILL 5s ./script.sh

# 保留退出码
timeout 10 ./script.sh
echo $?

# 防止超时
timeout 30m apt-get upgrade

# 在管道中使用
timeout 60 tail -f server.log

# 测试命令是否超时
timeout 5 ping -c 1 192.168.1.254
if [ $? -eq 124 ]; then
    echo "命令超时"
fi

# 注意：timeout 只能终止前台进程
# 对后台进程无效
```
