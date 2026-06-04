# Step 1.1 — 初始化 Rust 项目

## 上下文
读：SPEC.md 第三章（三层结构）、第四章（运行时架构）

## 目标
创建 Witness 的 Rust 项目骨架，安装依赖。

## 具体任务

1. 创建新的 Rust 项目
```bash
cargo new witness-lang
cd witness-lang
```

2. 在 `Cargo.toml` 添加依赖
```toml
[dependencies]
pest = "2"
pest_derive = "2"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

3. 创建基本目录结构
```
witness-lang/
├── src/
│   ├── main.rs
│   ├── parser/
│   │   ├── mod.rs
│   │   ├── ast.rs
│   │   └── witness.pest
│   ├── runtime/
│   │   └── mod.rs
│   └── storage/
│       └── mod.rs
├── examples/
│   └── hello.wit      # 第一个 Witness 程序
└── Cargo.toml
```

4. 在 `examples/hello.wit` 写入第一个 Witness 程序
```witness
feature Orders {
    step validate(data: dynamic) → validated {
        validated = checkSchema(data)
    }
}

fn checkSchema(data: dynamic): bool {
    return true
}
```

5. 在 `src/main.rs` 写入最小骨架
```rust
mod parser;
mod runtime;
mod storage;

fn main() {
    println!("Witness v0.3");
}
```

6. 在 `src/parser/mod.rs`、`src/runtime/mod.rs`、`src/storage/mod.rs` 写入空模块
```rust
// placeholder
```

## 成功标准
```bash
cargo build
```
无报错即成功。

## 完成后
更新 STATUS.md：步骤改为 Step 1.2
进入 [step2.md](./step2.md)
