# ifconfig 命令速查笔记

## 简介

`ifconfig`（Network Interface Config）是用于配置和显示网络接口信息的经典工具，可以查看、启用/禁用网卡、配置 IP 地址等。

## 常用参数

| 参数 | 说明 |
|------|------|
| `-a` | 显示所有网络接口（包括未启用的） |
| `up` | 启用指定网络接口 |
| `down` | 禁用指定网络接口 |
| `inet <IP>` | 为接口配置 IPv4 地址 |

## 常用示例

### 1. 查看所有网络接口信息

```bash
# 1. 查看所有网络接口信息
ifconfig
# 2. 查看指定网卡信息
ifconfig eth0
# 3. 禁用网卡
sudo ifconfig eth0 down
# 4. 启用网卡
sudo ifconfig eth0 up
# 4. 临时配置 IP 地址
sudo ifconfig eth0 192.168.1.100 netmask 255.255.255.0
```

## 注意事项

- **工具替代**：现代 Linux 发行版推荐使用 `ip` 命令（iproute2）替代 `ifconfig`，功能更强大
- **接口名称**：新系统可能使用 `ens33`、`enp0s3` 等可预测命名，而非传统的 `eth0`
