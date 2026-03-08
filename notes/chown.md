`chown` 是 Linux 系统中用来更改 **文件或目录的所有者（user）和所属群组（group）**  的命令。

## 基本语法

```bash
chown [选项] [新用户][:[新群组]] 文件/目录
```

| 语法示例 | 说明                              |
| ---------- | ----------------------------------- |
| `chown user file`         | 更改文件所有者为 `user`                 |
| `chown :group file`         | 更改文件所属群组为 `group`（可用 `chgrp` 实现） |
| `chown user:group file`         | 同时更改所有者和群组              |

## 常用选项说明

| 选项 | 含义                           |
| ------ | -------------------------------- |
| `-R`     | 递归处理子目录和文件           |
| `-v`     | 显示详细过程（verbose）        |
| `--reference=FILE`     | 将属主和群组设为参考文件的一致 |
| `-c`     | 仅输出发生改变的文件           |

## 常见用法示例

```bash
# 1. 更改文件所有者
sudo chown wm data.txt

# 2. 更改文件的所有者和所在群组
sudo chown wm:group1 data.txt

# 3. 只更改文件所在群组
sudo chown :group1 data.txt

# 4. 递归更改目录及其子文件的所有者和所在群组
sudo chown -R wm:group1 /home/wm/www

# 5. 使用参考文件的所有者和所在群组
sudo chown --reference=example.txt data.txt
```