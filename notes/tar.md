**功能**：压缩和解压缩文件。

**基本语法**：`tar [选项] [归档文件名] [要打包的文件或目录]`

- **归档文件名**：生成的归档文件的名称，通常以`.tar`、`.tar.gz`、`.tgz`、`.tar.bz2`等结尾。
- **要打包的文件或目录**：需要被归档的一个或多个文件、目录。

## 参考示例

- 解压缩

```bash
# 1. 解压 gzip 压缩的归档
tar -xzf archive.tar.gz
# 2. 解压 bzip 压缩的归档
tar -xjf archive.tar.bz2
# 3. 解压 xz 压缩的归档
tar -xJf archive.tar.xz
```

- 压缩

```bash
# 1. 创建一个未压缩的归档
tar -cvf backup.tar /home/user/documents
# 2. 创建一个 gzip 压缩的归档
tar -cvzf backup.tar.gz /home/user/documents
# 3. 创建一个 bzip2 压缩的归档
tar -cvjf backup.tar.bz2 /home/user/documents
```

## 常用选项

- ==`c`==：创建一个新的归档文件
- ==`v`==：显示执行过程的详细信息
- ==`x`==：从归档文件中提取文件呢
- ==`f`==：指定归档文件
- `z`：使用 gzip 压缩格式
- `j`：使用 bzip2 压缩格式
- `J`：使用 xz 压缩格式