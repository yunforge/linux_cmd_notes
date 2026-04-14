# file 命令速查笔记

## 简介

`file` 命令用于识别文件的类型。它通过检查文件的魔数（magic number）、文件内容特征以及文件系统的属性来判断文件类型，而不仅仅依赖文件扩展名。

## 常用参数

| 参数 | 说明 |
|------|------|
| `-b` |  brief 模式，不显示文件名，只显示文件类型 |

## 示例

```bash
# 1. 识别单个文件类型
$ file /bin/ls
/bin/ls: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV)
# 2. 批量识别多个文件 - 同时检测当前目录下所有 .txt 和 .sh 文件的类型
$ file *.txt *.sh
# 3. 仅输出文件类型 - 适用于脚本中仅需要类型描述的场景
$ file -b /bin/ls
ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV)
```
