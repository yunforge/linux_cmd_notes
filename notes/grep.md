`grep` 全称 global regular expression pint，用于在文件或标准输入中 **按模式查找匹配的行并输出**。

```bash
# 在指定文件中搜索匹配行
grep "error" app.log
# 在指定目录搜索匹配行并显示行号
grep -rn "TODO" ./src/
```

- `r`：递归搜索目录
- `n`：显示行号
