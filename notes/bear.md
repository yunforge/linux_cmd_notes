Bear（Build EAR）是一个用于生成 `compile_commands.json` 编译数据库的工具。

它能够拦截编译过程中的命令，为每个源文件记录完整的编译选项，从而让 clangd、clang-tidy、clang-static-analyzer 等工具能够理解项目构建配置。

```bash
# 1. 为 make 构建生成编译数据库
bear -- make
# 2. 为 CMake 项目生成 compile_commands.json
make build && cd build
cmake ..
bear -- make -j$(nproc)
# 3. 清理构建后重新生成并显示详细日志
make clean
bear -v --make -j8 2>&1 | tee bear.log
```

