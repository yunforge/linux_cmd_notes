# gh —— GitHub 官方命令行工具

`gh` 是 GitHub 官方命令行客户端，用于在终端中直接操作 GitHub。

管理仓库、Issue、Pull Request、Release、GitHub Actions、Gist、SSH 密钥等。

它通过 OAuth 或 Personal Access Token 认证，调用 GitHub REST/GraphQL API，省去手动拼 URL 与 `curl` 的繁琐。

## 常用参数与子命令

| 子命令 | 说明 |
|--------|------|
| `gh auth login` | 交互式登录（浏览器 OAuth 或粘贴 Token） |
| `gh auth status` | 查看当前认证状态与登录账号 |
| `gh auth switch` | 在多个已登录账号间切换 |
| `gh repo clone <repo>` | 克隆仓库（可用 `owner/repo` 简写） |
| `gh repo create` | 创建新仓库，可选择是否推送到远程 |
| `gh repo view` | 在终端查看仓库 README 与元信息 |
| `gh issue create/list/view` | 创建、列出、查看 Issue |
| `gh pr create` | 从当前分支创建 Pull Request |
| `gh pr checkout <id>` | 直接检出某 PR 的分支到本地 |
| `gh pr merge <id>` | 合并 PR（支持 squash/rebase/merge commit） |
| `gh pr status` | 查看当前仓库中与自己相关的 PR 状态 |
| `gh run list/view/watch` | 查看 GitHub Actions 运行状态并实时跟踪日志 |
| `gh release create <tag>` | 上传文件并创建 Release |
| `gh gist create` | 从文件或标准输入创建 Gist 代码片段 |
| `gh ssh-key add` | 上传本机公钥到 GitHub 账号 |
| `gh alias set` | 为常用命令设置别名 |
| `gh extension install` | 安装社区扩展（`gh-*` 仓库） |

常用全局标志：

- `-R, --repo <owner/repo>`：显式指定目标仓库，跳过当前目录推断
- `--json <fields>`：以 JSON 输出，便于脚本解析（配合 `jq`）
- `-q, --jq <expr>`：直接对 JSON 结果套用 jq 表达式
- **认证信息存储**：Token 默认保存在 `~/.config/gh/hosts.yml`（明文）。共享机器或容器中应改用环境变量 `GH_TOKEN`，或登录时选择密钥环存储。

## 示例

```bash
# 1. **登录并验证身份**
gh auth login
# 选择 GitHub.com -> HTTPS -> 浏览器登录；随后检查状态
gh auth status

# 2. **克隆仓库的简写方式**
# 无需完整 URL，gh 会自动补全为 git@github.com 或 https
gh repo clone cli/cli

# 3. **一键创建 PR 并推送当前分支**
# 自动以当前分支名、最新 commit 生成标题与正文
gh pr create --fill --assignee @me

# 4. **以纯文本查看 PR 并在浏览器中打开**
gh pr view 123 --comments      # 在终端查看评论
gh pr view 123 --web           # 交给浏览器打开网页

# 5. **跟踪 Actions 运行直到结束**
gh run list --limit 5          # 列出最近 5 次运行
gh run watch <run-id> --exit-status   # 实时刷新日志，失败时返回非零退出码

# 6. **创建 Release 并上传构建产物**
gh release create v1.2.0 ./dist/*.zip \
  --title "v1.2.0" --notes "修复登录超时问题" --latest

# 7. 列出本仓库所有打开的 Issue 标题，适合写进脚本
gh issue list --json number,title -q '.[] | "\(.number) \(.title)"'

# 8. **设置别名简化高频操作**
gh alias set pc 'pr create --fill --assignee @me'
gh pc   # 之后直接执行 gh pc 即可
```
