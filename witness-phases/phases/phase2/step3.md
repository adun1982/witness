# Step 2.3 — 执行 step 序列，记录时间

## 上下文
读：step2.1（Runtime）、step2.2（TextLog）

## 目标
把 Runtime 和 TextLog 连起来。解析 AST → 执行 step → 记录时间到日志。

## 具体任务

更新 `src/runtime/mod.rs` 的 `run_step` 和 `run_program`，集成 TextLog：

```rust
use crate::storage::TextLog;

pub struct Runtime {
    env: HashMap<String, Value>,
    pub step_events: Vec<StepEvent>,
    log: Option<TextLog>,   // 新增
}

impl Runtime {
    pub fn new() -> Self {
        Runtime {
            env: HashMap::new(),
            step_events: vec![],
            log: None,
        }
    }

    /// 启用步骤日志
    pub fn with_log(path: &str) -> Self {
        Runtime {
            env: HashMap::new(),
            step_events: vec![],
            log: Some(TextLog::new(path)),
        }
    }

    /// 执行 step，记录时间
    pub fn run_step(&mut self, step: &StepDecl, feature_name: &str, fn_registry: &HashMap<String, &FnDecl>) {
        let start = std::time::Instant::now();

        if let Some(body) = &step.body {
            for stmt in body {
                self.exec_stmt(stmt, fn_registry);
            }
        }

        let duration = start.elapsed().as_micros() as u64;

        // 记录到内存事件
        self.step_events.push(StepEvent {
            feature: feature_name.to_string(),
            step: step.name.clone(),
            duration_us: duration,
        });

        // 记录到文本日志
        if let Some(log) = &mut self.log {
            log.log_step(feature_name, &step.name, duration);
        }
    }

    /// 程序结束，确保日志写入
    pub fn finish(&mut self) {
        if let Some(log) = &mut self.log {
            log.close();
        }
    }
}
```

## 成功标准
```bash
cargo build
```
无报错即成功。

## 完成后
更新 STATUS.md：步骤改为 Step 2.4
进入 [step4.md](./step4.md)
