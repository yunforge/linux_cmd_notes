```markdown
# ripgrep (rg) 速查笔记

## 简介

ripgrep（简称 rg）是一款面向行的搜索工具，递归地在当前目录中搜索正则表达式模式。默认情况下，rg 会尊重 `.gitignore` 和 `.ignore` 文件，并自动跳过隐藏文件/目录和二进制文件。

## 常用参数

| 参数 | 说明 |
|------|------|
| `-i`, `--ignore-case` | 忽略大小写 |
| `-S`, `--smart-case` | 智能大小写（大写输入则区分大小写） |
| `-w`, `--word-regexp` | 只匹配整个单词 |
| `-n`, `--line-number` | 显示行号（默认启用） |
| `-l`, `--files-with-matches` | 只列出包含匹配的文件名 |
| `-c`, `--count` | 显示每个文件的匹配次数 |
| `-v`, `--invert-match` | 反向匹配（显示不匹配的行） |
| `-A N`, `--after-context N` | 显示匹配行后 N 行 |
| `-B N`, `--before-context N` | 显示匹配行前 N 行 |
| `-C N`, `--context N` | 显示匹配行前后各 N 行 |
| `-t TYPE`, `--type TYPE` | 只在指定类型的文件中搜索 |
| `-g GLOB`, `--glob GLOB` | 使用 glob 模式过滤文件 |
| `--hidden` | 搜索隐藏文件/目录 |
| `--no-ignore` | 不忽略 `.gitignore` 中的文件 |
| `-F`, `--fixed-strings` | 将模式视为纯字符串而非正则表达式 |
| `-o`, `--only-matching` | 只输出匹配的部分 |
| `-r`, `--replace STRING` | 用 STRING 替换匹配内容（仅显示，不修改文件） |
| `-j N`, `--threads N` | 使用 N 个线程搜索（默认自动检测） |

## 示例

### 1. 在当前目录递归搜索字符串

```bash
rg "function main"
```

在项目中搜索包含 `function main` 的所有行。

### 2. 指定文件类型搜索

```bash
rg -t js "console\.log"
```

只在 `.js` 文件中搜索 `console.log`。

### 3. 显示上下文内容

```bash
rg -C 3 "TODO"
```

搜索 `TODO` 并显示其前后各 3 行内容。

### 4. 查找特定函数定义

```bash
rg -w --type py "def fetch_data"
```

在 Python 文件中精确匹配 `def fetch_data` 这个单词。

### 5. 列出包含匹配的文件名

```bash
rg -l "api_key"
```

只输出包含 `api_key` 的文件路径列表。

### 6. 结合 glob 模式过滤文件

```bash
rg "config" -g "*.json" -g "!package*.json"
```

在 `.json` 文件中搜索 `config`，但排除 `package*.json` 文件。

### 7. 搜索隐藏文件并忽略 gitignore

```bash
rg --hidden --no-ignore "secret"
```

搜索所有文件，包括隐藏文件和被 `.gitignore` 忽略的文件。

## 注意事项

- **默认行为**：rg 会自动跳过 `.gitignore` 指定的文件、隐藏文件和二进制文件
- **性能优势**：rg 使用多线程和内存映射，比传统 grep 更快
- **正则语法**：默认使用 Rust 正则语法，支持 Unicode
- **输出着色**：rg 会自动检测终端并启用彩色输出，使用 `--color never` 可禁用
- **文件类型**：使用 `rg --type-list` 查看所有支持的文件类型
- **与 grep 的区别**：rg 默认递归搜索当前目录，无需指定 `-r` 参数
```