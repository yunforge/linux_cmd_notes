**功能**：设置环境变量或显示已导出的变量。
**语法格式**：`export [变量名[=值]]`

## 常用选项

- `-p`：显示所有导出的变量
- `-n`：取消导出变量
- `-f`：导出函数

## 示例

```bash
# 查看所有导出的环境变量
export -p

# 设置环境变量
export PATH=$PATH:/new/path
export JAVA_HOME=/usr/lib/jvm/java

# 临时设置（当前会话有效）
export MY_VAR="hello"

# 取消导出
export -n MY_VAR

# 在一条命令中设置并执行
export VAR="value" && command

# 定义并导出函数
export -f myfunc

# 查看特定变量
echo $PATH

# 删除变量
unset PATH
```

## 永久生效

```bash
# ~/.bashrc 或 ~/.profile
export PATH=$PATH:/custom/path
export EDITOR=vim

# 生效
source ~/.bashrc
# 或
. ~/.bashrc
```
