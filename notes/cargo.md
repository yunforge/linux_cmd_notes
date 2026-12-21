`cargo`：Rust 的包管理与构建工具，负责编译、测试与依赖管理。

```bash
# 新建一个二进制项目
cargo new hello
# 创建包含二进制 crate 的 package
cargo new my_bin --bin
# 创建包含库 crate 的 package
cargo new my_lib --lib
# 分析当前软件包并输出错误报告，但不编译生成目标文件
cargo check
# 编译并运行
cargo run
# 默认调试构建方式，产物 target/debug/
cargo build
# 发布模式构建，产物在 target/release/
cargo build --release
# 运行全部测试
cargo test
# 添加依赖并自动写入 Cargo.toml
cargo add serde
```

- `--release`：以优化模式构建，适合发布。
- `--bin`：指定要运行的二进制目标。
- `--vcs=git`：在 Git 仓库下新建一个包含 Git 仓库和 .gitignore 的 Rust 项目
- `-v`：输出详细编译日志。
