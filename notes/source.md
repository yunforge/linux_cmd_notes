**功能**：在当前 shell 中执行文件内容（常用于加载配置文件）。
**语法格式**：`source 文件名` 或 `. 文件名`

## 示例

```bash
# 加载配置文件
source ~/.bashrc

# 简写形式
. ~/.bashrc

# 在脚本中加载配置
#!/bin/bash
source config.sh

# 设置环境变量并保持
export VAR="value"
source env.sh

# 加载函数库
source functions.sh
```

## 常见用途

- 刷新 shell 配置：`source ~/.bashrc`
- 加载环境变量：`. env.sh`
- 在脚本中引用公共配置
- 加载函数库

## source vs 执行脚本

| 方式 | 说明 |
| ------ | ------ |
| `./script.sh` | 子 shell 中执行 |
| `source script.sh` | 当前 shell 执行 |
| `. script.sh` | 同 source |

**区别**：
- `./script.sh` 会在子 shell 中运行，变量不会影响当前 shell
- `source` 在当前 shell 运行，变量和函数会在当前 shell 中生效
