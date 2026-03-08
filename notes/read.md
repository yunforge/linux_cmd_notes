**功能**：从标准输入读取一行，或从文件读取一行存入变量。
**语法格式**：`read [选项] 变量名`

## 常用选项

- `-p <提示>`：显示提示符
- `-t <秒数>`：超时时间
- `-s`：静默模式（不显示输入）
- `-n <字符数>`：读取指定字符数
- `-a <数组>`：存入数组
- `-d <分隔符>`：指定行结束符
- `-r`：禁止反斜杠转义

## 示例

```bash
# 基本用法
echo "Enter your name:"
read name
echo "Hello, $name"

# 一行完成
read -p "Enter your name: " name

# 静默输入（密码）
read -sp "Enter password: " password
echo

# 读取多个变量
read -p "Enter name and age: " name age

# 读取到数组
read -a fruits
echo "${fruits[0]}"

# 指定读取字符数
read -n 5 variable

# 超时
read -t 5 -p "Enter value: " value

# 读取文件（逐行）
while read line; do
    echo "$line"
done < file.txt

# 读取文件（跳过第一行）
tail -n +2 file.txt | while read line; do
    echo "$line"
done

# 禁止反斜杠转义
read -r line
```
