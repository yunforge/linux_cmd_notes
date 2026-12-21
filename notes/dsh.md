```bash
# 杀死 DSH 的端口占用
# 确认端口占用者并终止主进程
ss -ltnp 'sport = :3080'
kill 40425
# 确认端口已经释放
ss -ltnp 'sport = :3080'
# 重新启用
dsh web
```
