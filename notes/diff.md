**功能**：比较两个文件的差异。
**语法格式**：`diff [选项] 文件1 文件2`

## 常用选项

- `-u`：使用统一输出格式（更易读）
- `-c`：使用上下文输出格式
- `-i`：忽略大小写差异
- `-w`：忽略所有空白字符差异
- `-r`：递归比较目录
- `-q`：仅显示是否不同，不显示详情
- `-s`：相同文件也显示

## 示例

```bash
# 比较两个文件
diff file1.txt file2.txt

# 统一格式比较（推荐）
diff -u file1.txt file2.txt

# 忽略大小写
diff -i old.txt new.txt

# 比较两个目录
diff -r dir1/ dir2/

# 并排比较
diff -y file1.txt file2.txt

# 仅显示是否不同
diff -q file1.txt file2.txt

# 生成补丁文件
diff -u old.txt new.txt > fix.patch

# 应用补丁
patch old.txt < fix.patch
```
