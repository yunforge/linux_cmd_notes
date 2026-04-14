# ip 命令速查笔记

网络配置工具（现代替代 ifconfig）。

## 常用对象

- `link`：网络接口
- `addr`：IP地址
- `route`：路由表
- `neigh`：ARP表
- `netns`：网络命名空间

## 示例

```bash
# 1. 显示所有网络接口
ip link show
# 2. 显示 IP 地址
ip addr show
# 3. 显示 IPv4 地址
ip -4 addr
# 4. 添加 IP 地址
ip addr add 192.168.1.100/24 dev eth0
# 5. 删除 IP 地址
ip addr del 192.168.1.100/24 dev eth0
# 6. 启用/禁用网络接口
ip link set eth0 up
ip link set eth0 down
# 7. 显示路由表
ip route show
# 8. 添加默认网关
ip route add default via 192.168.1.1
# 9. 添加静态路由
ip route add 10.0.0.0/24 via 192.168.1.1
# 10. 显示 ARP 表
ip neigh show
# 11. 删除 ARP 条目
ip neigh del 192.168.1.1 dev eth0
# 12. 显示网络统计
ip -s link
# 13. 显示网络命名空间
ip netns list
```
