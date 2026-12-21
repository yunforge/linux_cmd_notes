`uname` 是系统信息查询命令，用来显示**内核和系统架构相关信息**。

`lsb_release` 查发行版，`hostnamectl` 查 systemd 系统信息，`uname` 查内核本身。

```bash
# 查询内核名称
$ uname # 不带选项，默认等价于 uname -s
# 查询所有信息
$ uname -a
Linux myserver 5.15.0-91-generic #101-Ubuntu SMP Tue Nov 14 13:30:08 UTC 2023 x86_64 x86_64 x86_64 GNU/Linux
```

- `-s`：显示内核名称，如 `Linux`
- `-a`：显示所有信息
