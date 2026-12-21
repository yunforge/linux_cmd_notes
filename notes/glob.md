`glob` 


```bash
# 匹配当前目录下所有 .txt 文件
python -c "import glob; print(glob.glob('*.txt'))"

# 递归匹配所有子目录中的 .py 文件
python -c "import glob; print(glob.glob('**/*.py', recursive=True))"

# 只匹配目录（结果路径以斜杠结尾）
python -c "import glob; print(glob.glob('*/'))"

# 匹配文件名以单个数字开头图片
python -c "import glob; print(glob.glob('[0-9]*.png'))"
```

- `*`：匹配任意多个字符，但不跨越目录分隔符。
- `**`：递归匹配任意层级的子目录，需配合 `recursive=True`。
- `?`：精确匹配单个字符。
- `[...]`：匹配方括号内列出的任意一个字符，支持 `[0-9]` 区间。
