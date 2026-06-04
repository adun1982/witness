# Step 6.1 — @lock 工具链：CLI check 命令

## 上下文
读：SPEC.md 第七章（@lock 通过工具链拦截）

## 目标
@lock 不只是运行时打印一行文字，而是通过 CLI 命令检查代码中 @lock 区域是否被修改。

工作原理：
- 解析代码，找到所有 @lock 标记的 fn/step/const
- 与上次保存的 @lock 区域内容对比（git diff 或哈希对比）
- 发现差异时报告锁定违规

## 具体任务

### 1. 添加 CLI check 子命令

在 `Cargo.toml` 中添加命令行参数解析：
```toml
clap = { version = "4", features = ["derive"] }
```

重构 `src/main.rs` 为 CLI 工具：

```rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
#[command(name = "witness", version = "0.3")]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    /// 运行 Witness 程序
    Run {
        /// 源文件路径
        #[arg(default_value = "examples/hello.wit")]
        file: String,
        /// Release 模式，剥离 @observe
        #[arg(long)]
        release: bool,
        /// 发送 Actor 消息
        #[arg(long, num_args = 1..)]
        send: Vec<String>,
    },
    /// 检查 @lock 违规
    Check {
        /// 源文件路径
        #[arg(default_value = "examples/hello.wit")]
        file: String,
        /// 检查 @lock 区域是否被修改
        #[arg(long)]
        lock_violations: bool,
        /// 检查 @version 是否匹配
        #[arg(long)]
        version_mismatch: bool,
    },
}

fn main() {
    let cli = Cli::parse();

    match cli.command {
        Commands::Run { file, release, send } => {
            run_program(&file, release, send);
        }
        Commands::Check { file, lock_violations, version_mismatch } => {
            check(&file, lock_violations, version_mismatch);
        }
    }
}
```

### 2. 实现 check 命令

```rust
use std::collections::HashMap;

fn check(file: &str, lock_violations: bool, version_mismatch: bool) {
    let source = fs::read_to_string(file).expect("找不到源文件");
    let ast = match parser::parse(&source) {
        Ok(ast) => ast,
        Err(e) => {
            eprintln!("解析错误: {}", e);
            return;
        }
    };

    if lock_violations {
        check_lock_violations(&ast);
    }

    if version_mismatch {
        check_version_mismatch(&ast);
    }
}

fn check_lock_violations(program: &Program) {
    // 收集所有 @lock 标记的项
    let mut locked_items: HashMap<String, String> = HashMap::new();

    // 从 fn 中收集
    for fn_decl in &program.fns {
        if fn_decl.is_locked() {
            let hash = runtime::hash_fn(fn_decl);
            locked_items.insert(format!("fn:{}:{}", fn_decl.name, hash), fn_decl.name.clone());
            println!("[LOCK] fn {} 被 @lock 保护（hash: {}）", fn_decl.name, hash);
        }
    }

    // 从 feature 中收集
    for feature in &program.features {
        for fn_decl in &feature.fns {
            if fn_decl.is_locked() {
                let hash = runtime::hash_fn(fn_decl);
                locked_items.insert(format!("fn:{}:{}", fn_decl.name, hash), fn_decl.name.clone());
                println!("[LOCK] fn {} 被 @lock 保护（hash: {}）", fn_decl.name, hash);
            }
        }
        for step in &feature.steps {
            if step.annotations.iter().any(|a| a.is_lock()) {
                println!("[LOCK] step {} 被 @lock 保护", step.name);
            }
        }
    }

    // 与上次保存的锁定哈希对比（从 .witness-lock 文件读取）
    let lock_file = ".witness-lock";
    if fs::metadata(lock_file).is_ok() {
        let saved = fs::read_to_string(lock_file).unwrap();
        for line in saved.lines() {
            // 格式：fn:name:hash
            if let Some((kind, name, saved_hash)) = line.split(':').collect::<Vec<_>>().as_slice().get(..3) {
                // 查找当前的哈希
                let current_key = format!("{}:{}:{}", kind, name, *saved_hash);
                // 如果哈希变了，报告违规
                // 简化版：只检查 fn
                for fn_decl in &program.fns {
                    if fn_decl.name == *name && fn_decl.is_locked() {
                        let current_hash = runtime::hash_fn(fn_decl);
                        if current_hash != *saved_hash {
                            println!("[LOCK VIOLATION] fn {} 已被修改！", name);
                            println!("[LOCK] 旧哈希: {}，新哈希: {}", saved_hash, current_hash);
                            println!("[LOCK] 此函数被 @lock 保护，修改需要人类确认");
                        }
                    }
                }
            }
        }
    } else {
        // 第一次运行，保存当前锁定哈希
        println!("[LOCK] 首次运行，保存锁定哈希到 {}", lock_file);
        let mut content = String::new();
        for fn_decl in &program.fns {
            if fn_decl.is_locked() {
                let hash = runtime::hash_fn(fn_decl);
                content.push_str(&format!("fn:{}:{}\n", fn_decl.name, hash));
            }
        }
        fs::write(lock_file, content).ok();
    }
}
```

### 3. 生成 git hook 模板

创建 `scripts/pre-commit-hook.sh`：

```bash
#!/bin/bash
# Witness @lock 检查的 git pre-commit hook
# 安装：cp scripts/pre-commit-hook.sh .git/hooks/pre-commit

echo "检查 @lock 违规..."
witness check --lock-violations

# 如果有违规，阻止提交
if [ $? -ne 0 ]; then
    echo "❌ @lock 违规发现，提交被阻止"
    echo "请与人类确认后再修改 @lock 区域"
    exit 1
fi

echo "✓ @lock 检查通过"
```

## 成功标准
```bash
cargo build
witness check --lock-violations
```
输出所有 @lock 标记的项和锁定哈希。

## 完成后
更新 STATUS.md：步骤改为 Step 6.2
进入 [step2.md](./step2.md)