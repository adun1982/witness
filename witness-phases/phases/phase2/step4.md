# Step 2.4 — 集成到 main.rs

## 上下文
读：phases/phase1/step4.md（解析器）、step2.1（Runtime）、step2.2（TextLog）、step2.3（集成）

## 目标
完整的 main.rs：解析 → 构建 fn_registry → 执行 step → 记录日志。

## 具体任务

更新 `src/main.rs`：

```rust
mod parser;
mod runtime;
mod storage;

use std::fs;
use std::collections::HashMap;
use parser::ast::*;

fn main() {
    let source = fs::read_to_string("examples/hello.wit")
        .expect("找不到 examples/hello.wit");

    // 1. 解析
    let ast = match parser::parse(&source) {
        Ok(ast) => ast,
        Err(e) => {
            eprintln!("解析错误: {}", e);
            return;
        }
    };

    // 2. 构建 fn_registry（收集所有 fn，供 step 调用）
    let mut fn_registry: HashMap<String, &FnDecl> = HashMap::new();
    for fn_decl in &ast.fns {
        fn_registry.insert(fn_decl.name.clone(), fn_decl);
    }
    for feature in &ast.features {
        for fn_decl in &feature.fns {
            fn_registry.insert(fn_decl.name.clone(), fn_decl);
        }
    }

    // 3. 执行（带日志）
    let mut rt = runtime::Runtime::with_log("witness.log");
    rt.run_program(&ast, &fn_registry);

    // 4. 输出结果
    for event in &rt.step_events {
        let duration_ms = event.duration_us as f64 / 1000.0;
        println!("[{}] step {} → {:.3}ms", event.feature, event.step, duration_ms);
    }

    // 5. 确保日志写入
    rt.finish();

    println!("\n✓ 执行完成，日志已写入 witness.log");
}
```

更新 `examples/hello.wit`：
```witness
feature Orders {
    step load(source: string) → data {
        let x: int = 1
        let y: int = 2
        let z: int = x + y
    }
    step validate(data: dynamic) → validated {
        let ok: bool = true
    }
}

fn checkSchema(data: dynamic): bool {
    return true
}
```

## 成功标准
```bash
cargo run
```

终端输出：
```
[Orders] step load → 0.001ms
[Orders] step validate → 0.001ms

✓ 执行完成，日志已写入 witness.log
```

然后查看日志文件：
```bash
cat witness.log
```

输出：
```
[Orders] step load → 0.001ms
[Orders] step validate → 0.001ms
```

## 完成后
更新 STATUS.md：步骤改为 Step 2.5
进入 [test.md](./test.md)