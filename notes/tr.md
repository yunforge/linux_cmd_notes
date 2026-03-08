**功能**：字符转换或删除（translate）。
**语法格式**：`tr [选项] 集合1 [集合2]`

## 常用选项

- `-d`：删除指定字符
- `-s`：压缩连续重复字符
- `-c`：取补集

## 示例

```bash
# 小写转大写
echo "hello" | tr 'a-z' 'A-Z'
echo "hello" | tr '[:lower:]' '[:upper:]'

# 大写转小写
echo "HELLO" | tr 'A-Z' 'a-z'

# 删除指定字符
echo "hello world" | tr -d 'o'

# 删除数字
echo "test123" | tr -d '0-9'

# 删除空白字符
echo "hello   world" | tr -s ' '

# 压缩连续空格为单个
cat file.txt | tr -s ' '

# 删除换行符（合并为一行）
cat file.txt | tr -d '\n'

# 保留字母数字
echo "a1b2c3" | -c '[:alnum:]' -d

# 字符集
[:alnum:] - 字母和数字
[:alpha:] - 字母
[:digit:] - 数字
[:lower:] - 小写
[:upper:] - 大写
[:space:] - 空白字符
[:punct:] - 标点符号
```
