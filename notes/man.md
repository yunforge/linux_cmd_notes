- [Linux man pages online](https://www.man7.org/linux/man-pages/index.html)：man 在线手册页

`man` **文档按功能划分为以下章节（常见部分）** ：

- `1` : 可执行程序或 shell 命令（如 `ls`, `cp`）
- `2` : 系统调用（内核提供的函数，如 `open`, `fork`）
- `3` : 库调用（标准库中的函数，如 `printf`, `malloc`）
- `4` : 设备文件（如 `/dev/random`）
- `5` : 文件格式和规范（如 `/etc/passwd`）
- `6`：游戏
- `7` : 杂项（包括宏包和规范，如 `signal`）
- `8`：系统管理命令（通常仅限 root 用户使用）
- `9`：内核例程【非标准】

```bash
man printf 		# 默认优先显示章节1的文档
man 3 printf 	# 要求查看章节3的 C 库函数文档
man -k printf 	# 列出所有匹配的章节
apropos 		# 等效上一条命令

man man  
man intro		# 默认阅读第 1 节简介
man 3 intro 	# 阅读第 3 节简介

# 查看命令简述信息
$ man -f time
time (1)             - run programs and summarize system resource usage
time (2)             - get time in seconds
time (7)             - overview of time and timers
# 上面命令等效于
$ whatis time
time (1)             - run programs and summarize system resource usage
time (2)             - get time in seconds
time (7)             - overview of time and timers
```

## 说明书页的格式

每个说明书页被分为几个部分，每个部分都有自己的标头：

| 标头        | 含义                   |
| ------------- | ------------------------ |
| Name        | 命令的名称和用途       |
| Synopsis    | 命令语法               |
| Description | 完整描述（可能很长）   |
| Environment | 命令使用的环境变量     |
| Author      | 程序员的名字           |
| Files       | 对该命令重要的文件列表 |
| See also    | 查看相关信息的位置     |
| Diagnostics | 可能的错误和警告       |
| Bugs        | 错误、缺点、警告       |

## man中英文手册切换

```bash
# 下载中文 man 手册
sudo apt-get install manpages-zh

# 打开配置文件
vim ~/.config/fish/config.fish

# 文件中添加别名配置
alias man "man -M /usr/share/man" # 使用 man 查看英文手册
alias cman "man -M /usr/share/man/zh_CN" # 使用 cman 查看中文手册

# 使配置生效
source ~/.config/fish/config.fish
```


## 几个常用命令

| 命令         | 说明                 |
|--------------|----------------------|
| **通用命令** |                      |
| q            | 退出                 |
| h            | 显示帮助信息         |
| **阅读说明书页** |                  |
| <Space>      | 显示下一屏           |
| b            | 显示上一屏           |
| **搜索**     |                      |
| /pattern     | 向下搜索特定的模式   |
| ?pattern     | 向上搜索特定的模式   |
| n            | 向下搜索上一模式     |
| N            | 向上搜索上一模式     |
| **在说明书页中移动** |              |
| Return       | 向下移动 1 行        |
| g            | 移动到页的顶部       |
| G            | 移动到页的底部       |
