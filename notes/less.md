**功能**：用于浏览文本文件的内容。

基本语法：`less [选项] 文件`

如果不指定文件，`less` 会从标准输入读取数据。

## 参考示例

```bash
# 1. 基本用法
less example.txt 
# 2. 显示行号
less -N example.txt
```

## 常用选项

- `N`：显示行号