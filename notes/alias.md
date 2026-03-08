**功能**：创建命令别名，简化常用命令。
**语法格式**：`alias [别名='命令']`

## 临时别名（当前会话有效）

```bash
# 创建别名
alias ll='ls -la'

# 使用别名
ll

# 查看所有别名
alias

# 取消别名
unalias ll
```

## 永久别名（写入配置文件）

```bash
# ~/.bashrc 或 ~/.zshrc
echo "alias ll='ls -la'" >> ~/.bashrc
source ~/.bashrc
```

## 常用别名示例

```bash
# 文件操作
alias ll='ls -la'
alias la='ls -A'
alias l='ls -CF'
alias ..='cd ..'
alias ...='cd ../..'

# 安全操作
alias rm='rm -i'
alias cp='cp -i'
alias mv='mv -i'

# Git 常用
alias gs='git status'
alias ga='git add'
alias gc='git commit'
alias gp='git push'
alias gl='git pull'
alias gd='git diff'
alias gco='git checkout'
alias gb='git branch'

# Docker
alias d='docker'
alias dc='docker-compose'
alias dps='docker ps'
alias di='docker images'

# kubectl
alias k='kubectl'
alias kgp='kubectl get pods'
alias kgs='kubectl get svc'
alias kga='kubectl get all'

# 系统
alias ports='netstat -tulanp'
alias update='sudo apt update && sudo apt upgrade'
```
