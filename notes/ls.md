`ls` 全称 list，用于 **列出目录内容**。

```bash
$ ls -l
-rw-r--r--  1 alice dev   4096 Sep 27 10:30 app.log
drwxr-xr-x  2 alice dev   4096 Sep 26 09:00 backup
lrwxrwxrwx  1 root  root    11 Sep 25 08:00 link -&gt; /etc/hosts
```

- `-rw-r--r--`：文件类型+权限
    - `-` 普通文件
    - `d`：目录
    - `l`：软链接
    - `b`/`c`：块/字符设备
    - `s`：socket
    - `p`：管道
- `1`：硬链接数
- `alice`：所有者
- `dev`：所属组
- `4096`：大小（字节）
- `Sep 27 10:30`：最后修改时间
- `app.log`：文件名
