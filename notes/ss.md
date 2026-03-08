**功能**：查看网络连接、路由表、接口统计等。
**语法格式**：`ss [选项]`（现代工具，替代 netstat）

## 常用选项

- `-t`：TCP 连接
- `-u`：UDP 连接
- `-l`：监听中的 sockets
- `-a`：所有 sockets
- `-p`：显示进程
- `-n`：数字端口（不解析服务名）
- `-e`：扩展信息
- `-x`：显示 Unix 域 sockets
- `state <状态>`：过滤状态

## 常用组合

```bash
# 查看所有连接
ss -tan

# 查看监听端口
ss -tuln

# 查看 TCP 连接
ss -tn

# 查看 UDP 连接
ss -un

# 显示进程信息
ss -tulnp

# 查看连接详情
ss -te

# 过滤Established连接
ss state established

# 查看某端口
ss -tlnp | grep :80

# 查看某进程的所有连接
ss -tnp | grep ssh

# 查看内存使用
ss -m

# 显示计时器信息
ss -ti
```

## 状态过滤

```bash
# 已建立连接
ss state established

# 监听中
ss state listening

# 等待中
ss state time-wait
ss state close-wait
```

## 版替代旧 netstat

```bash
# 旧版 netstat
netstat -tuln
# 替代
ss -tuln

netstat -tnp
# 替代
ss -tnp
```
