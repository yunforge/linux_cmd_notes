`lscpu`：显示 CPU 架构、核心数、缓存与频率等硬件信息。

```bash
# 常用示例
lscpu              # 输出 CPU 架构与核心信息
lscpu -e           # 以表格列出每个逻辑 CPU
lscpu -p=CPU,CORE,SOCKET   # 只输出 CPU、核与槽位映射
lscpu -J           # 以 JSON 格式输出，便于脚本解析
```

- `-e`：按逻辑 CPU 逐行展开为表格
- `-p`：指定要输出的列，适合脚本处理
- `-J`：输出 JSON 格式
- `-b`：仅显示在线（可用）的 CPU
