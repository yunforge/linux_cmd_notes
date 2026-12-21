# fzf 命令速查笔记

## 简介

`fzf`（Fuzzy Finder）是一个**通用命令行模糊查找器**。

它从标准输入读取候选列表，通过交互式界面让用户输入关键词进行模糊匹配，快速定位并输出所选行。

## 常用参数

| 参数                    | 说明                                                    |
| ----------------------- | ------------------------------------------------------- |
| `-m`, `--multi`         | 允许多选（按 `Tab` 切换选中）                           |
| `--reverse`             | 界面倒序显示，输入框在顶部                              |
| `--height=N`            | 设置界面高度（如 `--height=40%`），不占满整个终端       |
| `--preview=CMD`         | 为每个候选项执行预览命令，`{}` 代表当前行内容           |
| `--preview-window=OPT`  | 预览窗口位置与大小（如 `right:50%`、`down:60%:wrap`）   |
| `-i`                    | 查找时忽略大小写                                        |
| `--exact`               | 关闭模糊匹配，改为精确子串匹配                          |
| `--delimiter=STR`       | 指定字段分隔符，配合 `--with-nth` 使用                  |
| `--with-nth=N`          | 仅显示/匹配指定字段（如 `2..`、`1,3`）                  |
| `--header=STR`          | 在界面顶部显示提示文本                                  |
| `--prompt=STR`          | 自定义输入提示符（默认 `>`）                            |
| `--bind=KEY:ACT`        | 绑定快捷键动作（如 `ctrl-d:half-page-down`）            |
| `--expect=KEY`          | 返回结果前输出用户按下的键（如 `ctrl-e`），用于分支处理 |
| `-q STR`, `--query=STR` | 启动时预填入的初始查询词                                |
| `-1`, `--select-1`      | 只有一个匹配时自动选中并退出                            |
| `--no-sort`             | 不对输入排序，保持原顺序                                |
| `--color=OPT`           | 自定义配色方案（如 `dark`、`light`、`bw`）              |

**界面内常用按键：**

- `↑` / `↓`：移动光标；`Enter`：确认选择
- `Tab`：标记/取消标记（多选模式）；`Ctrl-a` / `Ctrl-d`：全选 / 清除选择
- `Ctrl-k` / `Ctrl-j`：向上 / 向下移动（与 vim 风格一致）
- `Ctrl-r`：历史输入回溯（fzf 已默认接管 `Ctrl-r`）
- `Esc` / `Ctrl-c`：取消退出

## 示例

### 1. 模糊查找当前目录文件并用 vim 打开

将 `find` 的结果交给 fzf 筛选，所选文件传给 `vim`：

```bash
vim "$(find . -type f -not -path '*/.git/*' | fzf)"
```

说明：`-not -path '*/.git/*'` 用于排除版本库内部文件，避免干扰选择。

### 2. 多选文件并批量删除

开启多选模式，配合 `xargs` 批量处理：

```bash
find . -type f -name '*.log' | fzf --multi --reverse --header='选择要删除的日志文件' | xargs -r rm -v
```

说明：`xargs -r` 在输入为空时不执行 `rm`，避免误删当前目录。

### 3. 预览文件内容后编辑

为每个候选文件生成只读预览：

```bash
fzf --preview 'bat --color=always --style=numbers {} || cat {}' \
    --preview-window='right:60%:wrap' \
    --header='预览并选择文件'
```

说明：`{}` 会被替换为当前候选行内容；`bat` 不存在时回退到 `cat`。

### 4. 查找并切换 git 分支

利用 `--expect` 实现分支动作（检出 / 删除）：

```bash
git branch --all --format='%(refname:short)' | fzf \
    --expect=ctrl-d,ctrl-o \
    --header='Ctrl-o 检出 | Ctrl-d 删除' \
    --preview='git log --oneline --graph {} | head -20' | \
    read -r key branch; \
    [ -n "$branch" ] && { [ "$key" = "ctrl-d" ] && git branch -D "$branch" || git checkout "$branch"; }
```

说明：fzf 会先输出用户按下的功能键，再输出所选分支名，便于脚本化分支处理。

### 5. 命令历史增强检索

fzf 安装后默认提供 `Ctrl-r` 历史搜索，也可显式调用：

```bash
history | fzf --no-sort --tiebreak=index --preview 'echo {}' --header='搜索命令历史'
```

说明：`--no-sort` 保留历史原始顺序，`--tiebreak=index` 使等分结果按出现先后排列。

### 6. 按字段过滤进程并杀掉

以空格为分隔符，仅匹配 PID 与命令字段：

```bash
ps -ef | fzf --multi --header='选择要终止的进程' \
    --delimiter='\s+' --with-nth=2,8.. | \
    awk '{print $2}' | xargs -r kill -9
```

说明：预览列限定为第 2 列（PID）与第 8 列起（命令），避免用户名等字段干扰匹配；实际杀死进程仍从原始行取 PID。

### 7. 一键进入任意目录（配合 shell 函数）

将目录查找封装为可复用函数（写入 `~/.config/fish/functions` 或 `.bashrc`）：

```bash
function fzcd --description '模糊查找并切换目录'
    set -l dir (find . -type d -not -path '*/.git/*' 2>/dev/null | fzf --height=40% --reverse)
    if test -n "$dir"
        cd "$dir"
    end
end
```

说明：空结果时不执行 `cd`，防止误跳转；这是 fish 语法版本，bash 中需改用 `local dir=$(...)` 与 `[ -n "$dir" ]`。

## 快捷键

- `Ctrl` + `Alt` + `F`：搜索命令
- `Ctrl` + `Alt` + `L`：搜索 Git 日志
- `Ctrl` + `Alt` + `s`：搜索 Git 状态
- `Ctrl` + `R`：搜索命令历史
- `Ctrl` + `Alt` + `p`：搜索进程
