# locate 命令速查

## 简介

`locate` 是一个快速查找文件的命令，通过预构建的文件名数据库（通常由 `updatedb` 生成）进行搜索，比 `find` 速度更快，适合查找系统中已存在的文件。

```bash
locate [选项] <搜索模式>
```

**注意**：数据库通常每天由 cron 任务自动更新，或需手动执行 `sudo updatedb` 更新。

## 常用参数

- `-i, --ignore-case` 忽略大小写
- `-c, --count` 只输出匹配的文件数量
- `-l, --limit` 限制输出结果数量
- `-n, --linecount` 与 `-c` 类似，限制显示的行数
- `-r, --regex` 使用正则表达式匹配
- `-w, --wholename` 匹配完整路径（默认）
- `-b, --basename` 只匹配文件名部分
- `-e, --existing` 只显示存在的文件
- `-S, --statistics` 显示数据库统计信息

## 示例

```bash
# 1. 查找文件名包含 "nginx" 的文件
locate nginx
# 2. 忽略大小写，查找所有与 "README" 匹配的文件
locate -i README
# 3. 只输出匹配结果的数量
locate -c "*.conf"
# 4. 限制输出结果为 10 条
locate -l 10 "*.log"
# 5. 只匹配文件名，不匹配路径
locate -b "bashrc"
# 6. 使用正则表达式查找文件
locate -r "file[0-9]+\.txt"
# 7. 查找并确认文件是否存在（过滤已删除的文件）
locate -e "myfile.txt"
# 8. 显示数据库统计信息
locate -S
```

## 注意事项

- **数据库更新**：新建文件后可能无法立即找到，需运行 `sudo updatedb` 更新数据库。
- **权限限制**：普通用户只能搜索有读权限的路径，数据库中未索引的目录无法找到。
- **路径匹配**：默认匹配完整路径，使用 `-b` 可仅匹配文件名。
- **数据库位置**：通常位于 `/var/lib/mlocate/mlocate.db` 或 `/var/lib/locate/locatedb`。
- **性能优势**：由于使用预建索引，搜索速度远快于 `find` 的实时遍历。