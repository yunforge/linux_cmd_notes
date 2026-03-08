**功能**：强大的文本处理工具，主要用于模式匹配和数据提取。
**语法格式**：`awk 'pattern {action}' 文件名`

## 常用选项

- `-F`：指定字段分隔符（默认是空格/tab）
- `-v`：定义变量
- `-f`：从文件读取 awk 脚本

## 内置变量

| 变量 | 说明 |
| ------ | ------ |
| `$0` | 整行 |
| `$1-$n` | 第n个字段 |
| `NF` | 字段总数 |
| `NR` | 当前行号 |
| `FS` | 字段分隔符 |
| `OFS` | 输出字段分隔符 |

## 示例

```bash
# 打印第一列
awk '{print $1}' file.txt

# 使用空格作为分隔符（默认）
awk '{print $1, $3}' file.txt

# 使用指定分隔符
awk -F: '{print $1}' /etc/passwd

# 使用多个分隔符
awk -F'[,:\t]' '{print $1}' file.txt

# 打印行号和内容
awk '{print NR, $0}' file.txt

# 打印字段数
awk '{print NF}' file.txt

# 根据条件打印
awk '$3 > 50 {print $1, $3}' file.txt

# 统计总和
awk '{sum+=$2} END {print sum}' file.txt

# 使用 BEGIN 和 END
awk 'BEGIN {print "Start"} {print} END {print "End"}' file.txt

# 格式化输出
awk '{printf "%-10s %s\n", $1, $2}' file.txt

# 字符串函数
awk '{print length($1), $1}' file.txt
```
