`chgrp` 命令用于 <span data-type="text" style="color: var(--b3-font-color8);">更改文件或目录所属用户组</span>（group）。

## 命令格式

```bash
chgrp [选项] 新组名 文件/目录
```

## 常用参数

| 参数 | 作用说明                                    |
| ------ | --------------------------------------------- |
| `-R`     | 递归更改指定目录及其下所有子目录/文件的群组 |
| `-v`     | 显示每个处理过的文件信息（verbose）         |
| `-c`     | 只显示被修改的项目                          |
| `--reference=<参考文件>`     | 将目标文件的群组更改为参考文件的群组        |

## 常见用法示例

```bash
# 1. 将文件 data.txt 的群组修改为 wm
# 要求：修改者是文件所有者或具有 sudo 权限的用户，且 wm 必须存在于系统中
chgrp wm data.txt

# 2. 更改整个目录的群组（包括子文件）
chgrp -R wm /var/www

# 3. 将目标文件群组修改为参考文件的群组
chgrp --reference=example.txt data.txt # example.txt 和 data.txt 将属于相同的群组
```