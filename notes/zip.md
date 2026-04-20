```markdown
# zip 命令速查笔记

## 简介

`zip` 是一个用于创建、修改和提取 ZIP 压缩文件的命令行工具。它支持无损数据压缩，是 Linux/Unix 系统中处理 `.zip` 格式文件的标准工具，也可与 Windows、macOS 等系统兼容。

---

## 常用参数

| 参数 | 说明 |
|------|------|
| `-r` | 递归压缩，包含子目录 |
| `-q` | 安静模式，不显示压缩过程 |
| `-9` | 最高压缩级别（1-9，数字越大压缩率越高） |
| `-1` | 最快压缩速度（压缩率较低） |
| `-e` | 加密压缩文件（提示输入密码） |
| `-u` | 更新压缩包中的文件 |
| `-d` | 从压缩包中删除文件 |
| `-l` | 列出压缩包内容 |
| `-x` | 排除指定文件或模式 |
| `-j` | 仅存储文件，不保留目录结构 |

---

## 常用示例

### 1. 压缩单个文件

```bash
zip backup.zip document.txt
```

将 `document.txt` 压缩为 `backup.zip`。

### 2. 递归压缩整个目录

```bash
zip -r project.zip project/
```

将 `project` 目录及其所有子目录和文件压缩为 `project.zip`。

### 3. 使用最高压缩率并加密

```bash
zip -r -9 -e secure.zip important/
```

以最高压缩级别（`-9`）递归压缩 `important` 目录，并添加密码保护（`-e`）。

### 4. 排除特定文件后压缩

```bash
zip -r code.zip src/ -x "*.log" "*.tmp"
```

压缩 `src` 目录，但排除所有 `.log` 和 `.tmp` 文件。

### 5. 更新压缩包中的特定文件

```bash
zip -u backup.zip newfile.txt
```

将 `newfile.txt` 添加到已存在的 `backup.zip` 中，或更新同名文件。

### 6. 查看压缩包内容（不解压）

```bash
unzip -l archive.zip
```

列出 `archive.zip` 中的所有文件。

### 7. 从压缩包中删除文件

```bash
zip -d archive.zip "old/file.txt"
```

从 `archive.zip` 中删除 `old/file.txt`。

---

## 注意事项

- **递归压缩必需 `-r` 参数**：压缩目录时若省略 `-r`，只会创建一个空目录条目，不会包含目录内的文件。
- **覆盖提示**：默认情况下，若目标压缩包已存在，`zip` 会更新而非覆盖；可使用 `-f` 强制刷新现有条目。
- **文件名编码**：跨平台使用时注意文件名编码问题，Windows 常用 GBK/GB2312，Linux/macOS 常用 UTF-8。
- **大文件限制**：标准 ZIP 格式有 4GB 文件大小和 65535 条目限制，超大文件建议使用 `tar.gz` 或 `zip64` 扩展格式。
- **密码安全性**：ZIP 的传统加密算法较弱，敏感数据建议结合 `gpg` 等工具进行额外加密。
- **权限保留**：`zip` 默认会保留文件权限，但解压时可能需要使用 `unzip` 的 `-X` 参数恢复原始权限。

---

## 相关命令

- `unzip`：解压 ZIP 文件
- `tar`：创建/提取 tar 归档
- `gzip` / `gunzip`：GNU 压缩/解压工具
```