`lsblk`：list block devices 缩写，用来列出系统中的**块设备**信息，如硬盘、SSD、U 盘、分区、LVM、RAID、加密卷等。

一句话：`lsblk` 以树状结构显示块设备、分区、挂载点和容量。

```bash
$ lsblk
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda           8:0    0 465.8G  0 disk
├─sda1        8:1    0   512M  0 part /boot/efi
├─sda2        8:2    0 464.3G  0 part /
└─sda3        8:3    0     1G  0 part [SWAP]
nvme0n1     259:0    0 476.9G  0 disk
├─nvme0n1p1 259:1    0   512M  0 part /boot/efi
└─nvme0n1p2 259:2    0 476.4G  0 part /
```

- NAME：设备名
- MAJ:MIN：主设备号：次设备号
- RM：是否可移动，1 表示可移动，如 U 盘
- SIZE：容量
- R0：是否只读，1 表示只读
- TYPE：类型，如 `disk`、`part`、`lvm`、`crypt`、`rom`
- MOUNTPOINTS：挂载点
