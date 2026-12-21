`zoxide` 是一个智能目录跳转工具，可替代 `cd`。

它会记录你访问过的目录，并根据访问频率和最近访问时间自动排序，只需输入路径的几个关键字即可跳转。

| 参数                | 说明                                       |
| ------------------- | ------------------------------------------ |
| `-i, --interactive` | 使用 `fzf` 交互式选择目录（需安装 fzf）    |
| `-e, --exact`       | 仅匹配包含精确子字符串的路径，不做模糊匹配 |
| `-l, --list`        | 列出数据库中所有目录及权重，不执行跳转     |
| `-s, --score`       | 与 `--list` 配合，显示具体得分             |
| `-h, --help`        | 查看帮助信息                               |
| `-V, --version`     | 查看版本号                                 |

- `zoxide add <路径>` — 手动向数据库添加目录
- `zoxide query [关键词]` — 查询匹配的目录（`--list`、`--score`、`--interactive` 同样适用）
- `zoxide edit` — 用 `$EDITOR` 打开并编辑数据库内容
- `zoxide remove <路径>` — 从数据库移除指定目录

```bash
# 1. 跳转到名字中含有 foo 且匹配度最高的目录
z foo
# 2. 通过多级关键字精确定位（中间路径会被省略的关键字补全）：
z foo bar  # 表示在 foo 下查找含 bar 的目录，例如 /home/user/foo/project/bar。
# 3. 交互式选择，配合 `fzf` 从候选列表中挑一个：
z -i project
# 4. 精确匹配：只跳转路径中真正包含 `nixos-config` 的目录，排除模糊推断结果：
z -e nixos-config
# 5. 查看数据库中记录的所有目录及权重排序：
zoxide query --list --score
# 6. 手动添加一个尚未访问过的目录到数据库：
zoxide add /opt/workspace/docs
# 7. 清理失效或不再需要的目录记录：
zoxide remove /tmp/old-project
```
