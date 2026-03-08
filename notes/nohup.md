**功能**：忽略挂起信号运行命令，即使终端关闭进程也会继续运行。
**语法格式**：`nohup 命令 [&]`

## 示例

```bash
# 后台运行脚本
nohup ./script.sh &

# 后台运行并重定向输出
nohup ./script.sh > output.log 2>&1 &

# 后台运行忽略所有输入
nohup ./server > server.log 2>&1 &

# 指定端口后台运行
nohup python -m http.server 8080 > /dev/null 2>&1 &

# 常用场景
# 1. 启动长期运行的服务器
nohup java -jar app.jar &

# 2. 远程运行不中断任务
nohup ./train_model.sh > train.log 2>&1 &

# 3. 查看 nohup 进程
ps aux | grep nohup

# 4. 杀死 nohup 进程
kill $(jobs -p)
# 或
pkill -f "nohup.*script.sh"
```

## 与其他方式对比

| 方式 | 说明 |
| ------ | ------ |
| `nohup cmd &` | 忽略挂起，继续运行 |
| `screen` | 完整终端会话 |
| `tmux` | 类似 screen |
| `disown` | 从shell移除但继续运行 |
