`du`：disk usage 缩写，用来统计 **目录或文件占用了多少磁盘空间**。

- `df`：看整个文件系统还剩多少空间。
- `du`：看某个目录或文件具体占了多少空间。

```bash
$ du -sh /var/log
1.2G    /var/log
```

- `-s`：summary，显示总计
- `-h`：human-readable，人类可读
