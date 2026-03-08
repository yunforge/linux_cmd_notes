**功能**：显示文件的开头部分（默认10行）。
**语法格式**：`head [选项] 文件名`

## 常用选项

- `-n <行数>`：指定显示的行数
- `-c <字节数>`：指定显示的字节数
- `-q`：不显示文件名（多个文件时）
- `-v`：始终显示文件名

## 示例

```bash
# 显示文件前10行（默认）
head file.txt

# 显示前20行
head -n 20 file.txt

# 显示前100字节
head -c 100 file.txt

# 显示多个文件的前5行
head -n 5 file1.txt file2.txt

# 查看日志最新内容（结合 tail 使用）
head -n 1000 latest.log | tail -n 50
```
