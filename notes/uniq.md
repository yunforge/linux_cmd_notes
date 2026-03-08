**功能**：去除重复行（只对相邻的重复行有效，通常与 sort 配合使用）。
**语法格式**：`uniq [选项] 文件名`

## 常用选项

- `-c`：统计每行出现次数
- `-d`：只显示重复行
- `-u`：只显示不重复的行
- `-i`：忽略大小写
- `-f <n>`：忽略前 n 个字段
- `-s <n>`：忽略前 n 个字符

## 示例

```bash
# 去除相邻重复行
uniq file.txt

# 统计重复行出现次数
uniq -c file.txt

# 只显示重复行
uniq -d file.txt

# 只显示不重复的行
uniq -u file.txt

# 配合 sort 使用（先去重再排序）
sort file.txt | uniq

# 统计不重复行数量
sort file.txt | uniq | wc -l

# 统计每个值出现的次数
sort file.txt | uniq -c

# 忽略大小写
uniq -i file.txt
```
