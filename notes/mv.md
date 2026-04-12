# mv 命令速查笔记

## 简介

**功能**：能够对文件进行剪切和重命名操作。

## 示例

```bash
# 1. 将文件从一个位置移动到另一个目录
mv /path/to/source/file.txt /path/to/destination/
# 2. 将多个文件移动到同一目录
mv file1.txt file2.txt /path/to/destination/
# 3. 重命名单个文件
mv oldname.txt newname.txt
# 4. 重命名目录
mv olddir newdir
# 5. 移动文件并覆盖目标位置的同名文件
mv -f /path/to/source/file.txt /path/to/destination/file.txt
# 6. 移动整个目录到另一个目录
mv /path/to/source/directory /path/to/destination/
```

## 选项

- `-f`：表示强制覆盖，不会询问用户确认