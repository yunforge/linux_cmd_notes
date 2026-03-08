**功能**：定时任务管理。
**语法格式**：`crontab [选项]`

## 定时格式

```
┌───────────── 分钟 (0-59)
│ ┌─────────── 小时 (0-23)
│ │ ┌───────── 日 (1-31)
│ │ │ ┌─────── 月 (1-12)
│ │ │ │ ┌───── 星期 (0-6, 0=周日)
│ │ │ │ │
* * * * * 命令
```

## 常用示例

```bash
# 每分钟执行
* * * * * /path/to/script.sh

# 每小时执行
0 * * * * /path/to/script.sh

# 每天凌晨3点
0 3 * * * /path/to/script.sh

# 每周一凌晨3点
0 3 * * 1 /path/to/script.sh

# 每月1号凌晨3点
0 3 1 * * /path/to/script.sh

# 每10分钟
*/10 * * * * /path/to/script.sh

# 多个时间点
0 3,6,9 * * * /path/to/script.sh

# 范围：每天3-5点
0 3-5 * * * /path/to/script.sh
```

## 命令选项

```bash
# 编辑 crontab
crontab -e

# 查看 crontab
crontab -l

# 删除 crontab
crontab -r

# 指定用户（需root）
crontab -u username -l
```

## 常用环境变量

```bash
# crontab 中最好使用绝对路径
PATH=/usr/local/bin:/usr/bin:/bin

# 输出重定向
0 * * * * /path/to/script.sh >> /var/log/script.log 2>&1

# 静默执行
0 * * * * /path/to/script.sh > /dev/null 2>&1
```

## 注意事项

- 尽量使用绝对路径
- 记得将输出重定向到日志
- 注意时区问题
- 百分比(%)需要转义
