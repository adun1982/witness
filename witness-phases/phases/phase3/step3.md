# Step 3.3 — 编译时剥离 @observe（release 模式）

## 上下文
读：SPEC.md 第七章（@observe 编译时剥离）

## 目标
release 模式下，所有 @observe 语句在执行前被移除，不生成 JSON 文件。
debug 模式保留 @observe。

## 具体任务

### 1. 添加 release 标志

在 `src/main.rs` 中添加命令行参数：

```rust
use std::env;

fn main() {
    let args: Vec<String> = env::args().collect();
    let release_mode = args.contains(&"--release".to_string());
    
    // ...
    
    // 如果 release 模式，从 AST 中移除所有 @observe
    let mut ast = match parser::parse(&source) {
        Ok(ast) => ast,
        Err(e) => {
            eprintln!("解析错误: {}", e);
            return;
        }
    };

    if release_mode {
        strip_observes(&mut ast);
    }
    
    // ... 继续执行
}
```

### 2. 实现 strip_observes

```rust
fn strip_observes(program: &mut Program) {
    // 移除顶层 step 中的 @observe
    for step in &mut program.steps {
        if let Some(body) = &mut step.body {
            body.retain(|stmt| !matches!(stmt, Stmt::Observe { .. }));
        }
    }

    // 移除 feature 中的 @observe
    for feature in &mut program.features {
        for step in &mut feature.steps {
            if let Some(body) = &mut step.body {
                body.retain(|stmt| !matches!(stmt, Stmt::Observe { .. }));
            }
        }
        for fn_decl in &mut feature.fns {
            fn_decl.body.retain(|stmt| !matches!(stmt, Stmt::Observe { .. }));
        }
    }

    // 移除顶层 fn 中的 @observe
    for fn_decl in &mut program.fns {
        fn_decl.body.retain(|stmt| !matches!(stmt, Stmt::Observe { .. }));
    }
}
```

### 3. 使用方式

```bash
# debug 模式：保留 @observe，生成 JSON
cargo run

# release 模式：剥离 @observe，不生成 JSON
cargo run -- --release
```

## 成功标准
```bash
# debug 模式
cargo run
ls *.json    # 有 JSON 文件

# release 模式
cargo run -- --release
ls *.json    # 没有 JSON 文件（或之前的被覆盖）
```

## 完成后
更新 STATUS.md：步骤改为 Step 3.4
进入 [test.md](./test.md)
