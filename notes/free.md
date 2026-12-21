`free`：用来查看**系统内存和交换空间的使用情况**。

```bash
$ free -h
        total    used    free   shared  buff/cache   available
Mem:     15Gi   3.9Gi   9.4Gi    120Mi       2.2Gi        11Gi
Swap:   2.0Gi      0B   2.0Gi
```

- total：总内存
- used：已用内存
- free：完全空闲内存
- shared：共享内存，主要是 tmpfs
- buff/cache：内核缓冲和页缓存
- available：估计可分配给新应用的内存
