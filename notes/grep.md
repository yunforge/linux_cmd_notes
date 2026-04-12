# grep 命令速查

## 简介

`grep`（Global Regular Expression Print）是 Linux/Unix 系统中强大的文本搜索工具，用于在文件或标准输入中查找匹配指定正则表达式模式的行。

## 常用参数

| 参数 | 说明 |
|------|------|
| `-i` | 忽略大小写 |
| `-v` | 反向匹配，显示不包含匹配模式的行 |
| `-n` | 显示匹配行及其行号 |
| `-r` / `-R` | 递归搜索目录 |
| `-l` | 只显示包含匹配的文件名 |
| `-c` | 显示每个文件中匹配的行数 |
| `-w` | 只匹配整个单词 |
| `-o` | 只输出匹配的部分 |
| `-A n` | 显示匹配行及其后 n 行 |
| `-B n` | 显示匹配行及其前 n 行 |
| `-E` | 启用扩展正则表达式 |
| `--color=auto` | 高亮显示匹配内容 |

## 示例

### 1. 基本搜索

```bash
# 1. 基本搜索：在 file.txt 中查找包含 "pattern" 的行
grep "pattern" file.txt
# 2. 忽略大小写搜索：查找 syslog 中所有 error、ERROR、Error 等变体。
grep -i "error" /var/log/syslog
# 3. 显示行号并高亮：显示包含 "failed" 的行及其行号，并高亮匹配内容。
grep -n --color=auto "failed" /var/log/auth.log
# 4. 递归搜索目录：在 ./src/ 目录及子目录中递归搜索所有包含 "TODO" 的文件。
grep -r "TODO" ./src/
# 5. 反向匹配：显示 file.txt 中所有不包含 "exclude" 的行。
grep -v "exclude" file.txt
# 6. 显示匹配上下文：显示匹配行及其前 1 行、后 2 行内容。
grep -A 2 -B 1 "function" script.py
# 7. 使用扩展正则：匹配 "error"、"warning" 或 "critical"。
grep -E "error|warning|critical" /var/log/app.log
# 8. 统计匹配数量：统计并显示匹配 "localhost" 的行数。
grep -c "localhost" /etc/hosts  
```

## 注意事项

- `grep` 默认使用基础正则表达式，复杂模式需使用 `-E` 启用扩展正则
- 搜索含特殊字符（如 `*`, `.`, `?`）的模式时需转义或加引号
- 大文件搜索时可配合 `head`、`less` 等命令使用
- 递归搜索默认不跟随符号链接，需用 `-R` 明确指定