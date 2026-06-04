# Step 5.2 — Actor 运行时：状态 + 消息队列

## 上下文
读：step5.1（Actor AST）、phases/phase2/step1（Runtime）

## 目标
实现真正的 Actor 运行时：
- 每个 Actor 有独立的状态
- 消息队列（VecDeque），send 投递到邮箱
- tick 轮询执行，不是递归调用
- Actor 的 step 复用统一 Runtime 的 eval/exec

## 具体任务

### 1. Actor 实例

```rust
use std::collections::VecDeque;

// Actor 消息
#[derive(Debug, Clone)]
pub struct Message {
    pub target: String,        // 目标 Actor 名
    pub message_type: String,  // 消息类型（对应 step 名）
    pub fields: HashMap<String, Value>,
}

// Actor 实例
pub struct ActorInstance {
    pub name: String,
    pub state: HashMap<String, Value>,
    pub steps: Vec<StepDecl>,
    pub fns: Vec<FnDecl>,
}

impl ActorInstance {
    pub fn from_decl(decl: &ActorDecl) -> Self {
        let mut state = HashMap::new();

        // 初始化 state
        if let Some(state_block) = &decl.state {
            for field in &state_block.fields {
                let initial = if let Some(expr) = &field.initial_value {
                    // 简化：直接用默认值
                    match field.type_expr {
                        TypeExpr::Int => Value::Int(0),
                        TypeExpr::Float => Value::Float(0.0),
                        TypeExpr::String => Value::Str(String::new()),
                        TypeExpr::Bool => Value::Bool(false),
                        _ => Value::Null,
                    }
                } else {
                    Value::Null
                };
                state.insert(field.name.clone(), initial);
            }
        }

        ActorInstance {
            name: decl.name.clone(),
            state,
            steps: decl.steps.clone(),
            fns: decl.fns.clone(),
        }
    }
}
```

### 2. Actor 系统

```rust
pub struct ActorSystem {
    pub actors: HashMap<String, ActorInstance>,
    pub mailboxes: HashMap<String, VecDeque<Message>>,
    pub step_events: Vec<StepEvent>,
    log: Option<TextLog>,
}

impl ActorSystem {
    pub fn new() -> Self {
        ActorSystem {
            actors: HashMap::new(),
            mailboxes: HashMap::new(),
            step_events: vec![],
            log: None,
        }
    }

    pub fn with_log(path: &str) -> Self {
        ActorSystem {
            actors: HashMap::new(),
            mailboxes: HashMap::new(),
            step_events: vec![],
            log: Some(TextLog::new(path)),
        }
    }

    /// 注册一个 Actor
    pub fn register(&mut self, decl: &ActorDecl) {
        let name = decl.name.clone();
        let instance = ActorInstance::from_decl(decl);
        self.actors.insert(name.clone(), instance);
        self.mailboxes.insert(name, VecDeque::new());
    }

    /// 发送消息（投递到邮箱，不直接执行）
    pub fn send(&mut self, msg: Message) {
        if let Some(mailbox) = self.mailboxes.get_mut(&msg.target) {
            mailbox.push_back(msg);
        } else {
            eprintln!("[ActorSystem] 未知目标: {}", msg.target);
        }
    }

    /// 轮询执行所有邮箱中的消息
    /// 返回本轮处理的消息数量
    pub fn tick(&mut self) -> usize {
        let mut processed = 0;

        // 收集所有 Actor 的待处理消息
        let actor_names: Vec<String> = self.actors.keys().cloned().collect();

        for actor_name in &actor_names {
            // 取出该 Actor 的所有消息
            let messages: Vec<Message> = if let Some(mailbox) = self.mailboxes.get_mut(actor_name) {
                mailbox.drain(..).collect()
            } else {
                continue;
            };

            // 逐条处理
            for msg in messages {
                self.process_message(actor_name, &msg);
                processed += 1;
            }
        }

        processed
    }

    /// 处理一条消息
    fn process_message(&mut self, actor_name: &str, msg: &Message) {
        let actor = self.actors.get_mut(actor_name).unwrap();

        // 找到对应的 step handler
        let step = actor.steps.iter().find(|s| s.name == msg.message_type);
        if step.is_none() {
            eprintln!("[Actor:{}] 未知的消息类型: {}", actor_name, msg.message_type);
            return;
        }

        let step = step.unwrap().clone();
        let start = std::time::Instant::now();

        // 创建 Runtime，注入 Actor 的 state 到环境
        let mut env = HashMap::new();
        for (k, v) in &actor.state {
            env.insert(format!("this.state.{}", k), v.clone());
        }
        // 注入消息字段到环境
        for (k, v) in &msg.fields {
            env.insert(k.clone(), v.clone());
        }

        let mut rt = Runtime::with_env(env);

        // 构建 fn_registry
        let mut fn_registry: HashMap<String, &FnDecl> = HashMap::new();
        for fn_decl in &actor.fns {
            fn_registry.insert(fn_decl.name.clone(), fn_decl);
        }

        // 执行 step body
        if let Some(body) = &step.body {
            for stmt in body {
                rt.exec_stmt(stmt, &fn_registry);

                // 处理 send 语句（把消息投递到 ActorSystem）
                if let Stmt::Send { target, message, fields } = stmt {
                    let _ = (target, message, fields);
                    // send 的处理需要通过回调，这里先标记
                    // 实际实现需要 ActorSystem 的可变引用传入 Runtime
                }
            }
        }

        // 同步 Runtime 环境回到 Actor state
        for (k, v) in rt.env() {
            if k.starts_with("this.state.") {
                let state_key = k.strip_prefix("this.state.").unwrap();
                if let Some(actor) = self.actors.get_mut(actor_name) {
                    actor.state.insert(state_key.to_string(), v);
                }
            }
        }

        let duration = start.elapsed().as_micros() as u64;
        self.step_events.push(StepEvent {
            feature: actor_name.to_string(),
            step: step.name.clone(),
            duration_us: duration,
        });

        if let Some(log) = &mut self.log {
            log.log_step(actor_name, &step.name, duration);
        }
    }

    /// 持续轮询直到所有消息处理完
    pub fn run_until_idle(&mut self) {
        loop {
            let processed = self.tick();
            if processed == 0 {
                break;
            }
            // 新的 send 可能在 tick 中产生，继续轮询
        }
    }
}
```

### 3. 处理 send 语句

send 语句在 step 执行中产生新消息，需要投递到 ActorSystem。
这需要在 Runtime 和 ActorSystem 之间建立通信。

简化方案：Runtime 维护一个待发送消息队列，tick 结束后由 ActorSystem 收集。

```rust
// 在 Runtime 中添加
pub struct Runtime {
    env: HashMap<String, Value>,
    declared_types: HashMap<String, TypeExpr>,
    pub step_events: Vec<StepEvent>,
    pub pending_sends: Vec<Message>,    // 新增
    log: Option<TextLog>,
}

// exec_stmt 中处理 send
Stmt::Send { target, message, fields } => {
    let mut msg_fields = HashMap::new();
    for (name, expr) in fields {
        msg_fields.insert(name.clone(), self.eval_expr(expr, fn_registry));
    }
    self.pending_sends.push(Message {
        target: target.clone(),
        message_type: message.clone(),
        fields: msg_fields,
    });
}
```

ActorSystem.tick() 中：
```rust
// 执行完所有 Actor 的消息后，收集 pending_sends
for actor_name in &actor_names {
    if let Some(actor) = self.actors.get_mut(actor_name) {
        // ... 执行 step ...
        // 收集 Runtime 的 pending_sends
        for msg in rt.pending_sends.drain(..) {
            self.send(msg);
        }
    }
}

// 下一轮 tick 会处理这些新消息
```

## 成功标准
```bash
cargo build
```
无报错即成功。

## 完成后
更新 STATUS.md：步骤改为 Step 5.3
进入 [step3.md](./step3.md)
