# Step 5.3 — Actor step 记录到步骤日志 + 集成到 main.rs

## 上下文
读：step5.2（Actor 运行时）、phases/phase2/step4（main.rs 集成）

## 目标
1. Actor 的 step 执行时间也记录到步骤日志
2. 更新 main.rs，支持 Actor 的注册和执行
3. 提供 CLI 方式触发 Actor 消息

## 具体任务

### 1. 更新 main.rs

```rust
mod parser;
mod runtime;
mod storage;

use std::fs;
use std::collections::HashMap;
use parser::ast::*;

fn main() {
    let args: Vec<String> = std::env::args().collect();
    let release_mode = args.contains(&"--release".to_string());

    let source = fs::read_to_string("examples/hello.wit")
        .expect("找不到 examples/hello.wit");

    // 1. 解析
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

    // 2. 构建 fn_registry
    let mut fn_registry: HashMap<String, &FnDecl> = HashMap::new();
    for fn_decl in &ast.fns {
        fn_registry.insert(fn_decl.name.clone(), fn_decl);
    }
    for feature in &ast.features {
        for fn_decl in &feature.fns {
            fn_registry.insert(fn_decl.name.clone(), fn_decl);
        }
    }

    // 3. 执行普通 step（带日志）
    let mut rt = runtime::Runtime::with_log("witness.log");
    rt.run_program(&ast, &fn_registry);

    for event in &rt.step_events {
        let duration_ms = event.duration_us as f64 / 1000.0;
        println!("[{}] step {} → {:.3}ms", event.feature, event.step, duration_ms);
    }
    rt.finish();

    // 4. 注册和执行 Actor
    let mut actor_system = runtime::ActorSystem::with_log("witness_actor.log");

    for feature in &ast.features {
        for actor_decl in &feature.actors {
            actor_system.register(actor_decl);
            println!("[Actor] 注册: {}", actor_decl.name);
        }
    }

    // 如果命令行指定了发送消息
    if args.len() >= 4 && args[1] == "send" {
        let target = &args[2];
        let message_type = &args[3];
        let mut fields = HashMap::new();
        // 简单解析参数：key=value
        for arg in args.iter().skip(4) {
            if let Some((k, v)) = arg.split_once('=') {
                let val = if let Ok(n) = v.parse::<i64>() {
                    runtime::Value::Int(n)
                } else if let Ok(f) = v.parse::<f64>() {
                    runtime::Value::Float(f)
                } else {
                    runtime::Value::Str(v.to_string())
                };
                fields.insert(k.to_string(), val);
            }
        }
        actor_system.send(runtime::Message {
            target: target.clone(),
            message_type: message_type.clone(),
            fields,
        });
        println!("[Actor] 发送: {} → {}.{}", target, target, message_type);
    }

    // 执行直到空闲
    actor_system.run_until_idle();

    // 输出 Actor 执行结果
    for event in &actor_system.step_events {
        let duration_ms = event.duration_us as f64 / 1000.0;
        println!("[{}] step {} → {:.3}ms", event.feature, event.step, duration_ms);
    }
}
```

### 2. CLI 用法

```bash
# 执行普通 step
cargo run

# 向 Actor 发送消息
cargo run send Counter increment amount=5
```

### 3. 日志格式

`witness.log`（普通 step）：
```
[Orders] step load → 0.001ms
```

`witness_actor.log`（Actor step）：
```
[Counter] step increment → 0.002ms
[Logger] step log → 0.001ms
```

## 成功标准
```bash
cargo build
```
无报错。

```bash
cargo run send Counter increment amount=5
```
输出：
```
[Actor] 注册: Counter
[Actor] 发送: Counter → Counter.increment
[Counter] step increment → 0.002ms
```

## 完成后
更新 STATUS.md：步骤改为 Step 5.4
进入 [test.md](./test.md)
