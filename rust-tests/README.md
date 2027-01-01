# lxui Rust 回归

这些端到端回归原在主仓库 `crates/lx/tests/lxui.rs`，随包迁到本仓库，用 `lx` 实际运行 `examples/` 下的示例并断言输出。

```sh
# 指向任意可用的 lx 编译器（例如主仓库的 target/release/lx）
LX_BIN=/path/to/lx cargo test --manifest-path rust-tests/Cargo.toml
```
