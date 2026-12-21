`lshw`，List Hardware 缩写：用来**查看系统硬件详细信息**。

一句话总结：`lshw` 列出 CPU、内存、主板、磁盘、网卡、显卡、USB 等硬件信息。

```bash
# 查看 CPU
sudo lshw -class processor
# 查看内存
sudo lshw -class memory
# 查看磁盘
sudo lshw -class disk
# 查看网卡
sudo lshw -class network
```
