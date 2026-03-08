**功能**：文本流编辑器，用于自动编辑文件或文本转换。
**语法格式**：`sed [选项] '命令' 文件名`

## 常用选项

- `-n`：仅显示处理后的结果
- `-i`：直接修改文件内容
- `-e`：多点编辑
- `-f`：从文件读取编辑命令

## 常用命令

| 命令 | 说明 | 示例 |
| ------ | ------ | ------ |
| `s/old/new/` | 替换 | `s/foo/bar/` |
| `s/old/new/g` | 全局替换 | `s/foo/bar/g` |
| `d` | 删除 | `3d` 删除第3行 |
| `p` | 打印 | `1,3p` 打印1-3行 |
| `i\` | 插入 | `1i\text` 在第1行前插入 |
| `a\` | 追加 | `1a\text` 在第1行后追加 |

## 示例

```bash
# 替换文件中的字符串（只显示，不修改）
sed 's/old/new/' file.txt

# 全局替换
sed 's/old/new/g' file.txt

# 直接修改文件
sed -i 's/old/new/g' file.txt

# 删除第3行
sed '3d' file.txt

# 删除空行
sed '/^$/d' file.txt

# 删除以 # 开头的行
sed '/^#/d' file.txt

# 显示第5-10行
sed -n '5,10p' file.txt

# 多点编辑
sed -e 's/foo/bar/g' -e 's/hello/world/g' file.txt

# 使用正则表达式
sed -n '/start/,/end/p' file.txt

# 替换第2行
sed '2s/old/new/' file.txt
```
