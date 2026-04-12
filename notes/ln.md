# ln 命令笔记

## 简介

**功能**：创建文件链接（软链接和硬链接）。
**语法格式**：`ln [选项] 源文件 链接名`

## 类型

- **硬链接**：指向同一个文件的多个名称，共享 inode，不能跨分区
- **软链接**：类似快捷方式，指向文件路径，可以跨分区

## 选项

- `-s`：创建软链接
- `-f`：强制创建（覆盖已存在的链接）
- `-i`：覆盖前询问
- `-v`：显示详细信息

## 示例

```bash
# 创建硬链接
ln file file_hard
# 创建软链接
ln -s file file_soft

# 为目录创建软链接
ln -s /path/to/dir link_name
# 强制创建（覆盖已有链接）
ln -sf file link_name
# 显示详细信息
ln -sv file link_name

# 查看链接目标
ls -l link_name
readlink link_name

# 查看文件的硬链接数
ls -l file

# 软链接指向不存在的目标（断开的链接）
ln -s /nonexistent broken_link
```
