**功能**：测试网络连通性和延迟。
**语法格式**：`ping [选项] 目标主机`

## 常用选项

- `-c <次数>`：发送次数
- `-i <秒数>`：间隔时间
- `-t <TTL>`：设置TTL
- `-s <字节>`：数据包大小
- `-W <秒数>`：等待超时
- `-4/-6`：强制 IPv4/IPv6

## 示例

```bash
# 测试连通性（默认无限）
ping google.com

# 发送4次
ping -c 4 google.com

# 快速 ping（间隔1秒）
ping -i 1 -c 4 google.com

# 指定数据包大小
ping -s 1000 google.com

# 同时显示IP
ping -c 4 google.com

# 记录路由
ping -R google.com

# 禁止DNS解析
ping -n google.com

# 批量检测网段
for ip in 192.168.1.{1..254}; do ping -c 1 -W 1 $ip & done
```
