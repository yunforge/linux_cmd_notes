`readelf`：查看 ELF 文件头、节区、符号表与动态链接信息。

```bash
# 查看 ELF 文件头（架构、类型、入口地址）
readelf -h /bin/ls

# 列出所有节区及其大小与偏移
readelf -S /bin/ls

# 查看符号表，定位未定义或导出符号
readelf -s /bin/ls

# 查看动态段：依赖库、RPATH、NEEDED
readelf -d /bin/ls
```

- `-h`：显示 ELF 文件头，快速确认架构与入口点。
- `-S`：列出节区表，查看各节大小、偏移与标志。
- `-s`：显示符号表，排查未定义符号与导出符号。
- `-d`：显示动态段，检查依赖库与 RPATH/RUNPATH。
