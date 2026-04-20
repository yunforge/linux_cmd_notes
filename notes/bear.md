```markdown
# Bear 命令速查笔记

## 简介

Bear（Build EAR）是一个用于生成 `compile_commands.json` 编译数据库的工具。它能够拦截编译过程中的命令，为每个源文件记录完整的编译选项，从而让 clangd、clang-tidy、clang-static-analyzer 等工具能够理解项目构建配置。

## 常用参数

| 参数 | 说明 |
|------|------|
| `-o <file>` | 指定输出文件路径（默认：`compile_commands.json`） |
| `-v` | 显示详细输出，便于调试 |
| `--append` | 将结果追加到已有文件，而非覆盖 |
| `--exclude <regex>` | 排除匹配正则表达式的文件 |
| `--libdir <path>` | 指定库文件目录 |
| `--use-wrapper` | 使用预加载包装器模式（非默认的 ptrace 模式） |
| `--wrapper <name>` | 指定包装器名称（配合 `--use-wrapper`） |
| `--field-output <file>` | 指定输出字段映射文件 |
| `--field-compiler <file>` | 指定编译器字段映射文件 |

## 使用示例

### 1. 基本用法：为 make 构建生成编译数据库

```bash
bear -- make
```

### 2. 为 CMake 项目生成 compile_commands.json

```bash
mkdir build && cd build
cmake ..
bear -- make -j$(nproc)
```

### 3. 指定输出文件名并追加到已有数据库

```bash
bear -o compile_commands_new.json --append -- make clean all
```

### 4. 排除特定目录的编译命令

```bash
bear --exclude ".*test.*|.*third_party.*" -- make
```

### 5. 使用包装器模式（某些受限环境下的替代方案）

```bash
bear --use-wrapper --wrapper cc -- make CC=intercept-cc
```

### 6. 清理构建后重新生成并显示详细日志

```bash
make clean
bear -v -- make -j8 2>&1 | tee bear.log
```

## 注意事项

- **依赖问题**：Bear 依赖 ptrace 系统调用，在某些容器环境（如 Docker 默认配置）或受限沙箱中可能无法正常工作，此时可尝试 `--use-wrapper` 模式
- **嵌套调用**：Bear 会拦截子进程，但如果构建脚本直接调用预编译好的二进制文件而非编译器，则无法捕获
- **路径问题**：生成的 `compile_commands.json` 中的路径是相对于执行 bear 命令的目录，建议在项目根目录运行
- **与 CMake 对比**：CMake 原生支持 `CMAKE_EXPORT_COMPILE_COMMANDS=ON` 生成编译数据库，对于 CMake 项目建议优先使用原生方式；Bear 更适用于没有原生支持的构建系统（如 Makefile、autotools）
- **版本兼容性**：Bear 2.x 与 3.x 的配置文件格式不同，升级时注意检查配置文件兼容性
```