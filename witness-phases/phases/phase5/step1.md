# Step 5.1 — Actor 语法和 AST

## 上下文
读：SPEC.md 第四章（Actor 模型）、phases/phase1/step2.md（pest 语法规则）

## 目标
在 pest 语法和 AST 中添加 Actor 相关的结构：
- actor 声明
- state 块
- Actor 内部的 step
- send 语句（已在 Phase 1 定义）

## 具体任务

### 1. 更新 pest 语法

在 `src/parser/witness.pest` 中添加：

```pest
// Actor 声明
actor_decl = { "actor" ~ identifier ~ "{" ~ state_block? ~ (step_decl | fn_decl)* ~ "}" }

// state 块
state_block = { "state" ~ "{" ~ state_field* ~ "}" }
state_field = { identifier ~ ":" ~ type_expr ~ ("=" ~ expr)? }
```

在 feature_decl 中添加 actor：
```pest
feature_decl = { "feature" ~ identifier ~ "{" ~ (actor_decl | step_decl | fn_decl)* ~ "}" }
```

在 program 中添加顶层 actor（可选）：
```pest
program = { SOI ~ (feature_decl | actor_decl | fn_decl | step_decl)* ~ EOI }
```

### 2. 更新 AST

在 `src/parser/ast.rs` 中添加：

```rust
// state 字段
#[derive(Debug, Serialize, Deserialize, Clone)]
pub struct StateField {
    pub name: String,
    pub type_expr: TypeExpr,
    pub initial_value: Option<Expr>,
}

// state 块
#[derive(Debug, Serialize, Deserialize, Clone)]
pub struct StateBlock {
    pub fields: Vec<StateField>,
}

// Actor 声明
#[derive(Debug, Serialize, Deserialize, Clone)]
pub struct ActorDecl {
    pub name: String,
    pub state: Option<StateBlock>,
    pub steps: Vec<StepDecl>,
    pub fns: Vec<FnDecl>,
}
```

更新 FeatureDecl 和 Program：
```rust
pub struct FeatureDecl {
    pub name: String,
    pub steps: Vec<StepDecl>,
    pub fns: Vec<FnDecl>,
    pub actors: Vec<ActorDecl>,   // 新增
}

pub struct Program {
    pub features: Vec<FeatureDecl>,
    pub fns: Vec<FnDecl>,
    pub steps: Vec<StepDecl>,
    pub actors: Vec<ActorDecl>,   // 新增（顶层 Actor）
}
```

### 3. 更新解析器

在 `src/parser/mod.rs` 中添加 actor 的解析逻辑：
```rust
Rule::actor_decl => parse_actor(pair),
```

```rust
fn parse_actor(pair: pest::iterators::Pair<Rule>) -> ActorDecl {
    let mut name = String::new();
    let mut state = None;
    let mut steps = vec![];
    let mut fns = vec![];

    for inner in pair.into_inner() {
        match inner.as_rule() {
            Rule::identifier => name = inner.as_str().to_string(),
            Rule::state_block => state = Some(parse_state_block(inner)),
            Rule::step_decl => steps.push(parse_step_decl(inner)),
            Rule::fn_decl => fns.push(parse_fn_decl(inner)),
            _ => {}
        }
    }

    ActorDecl { name, state, steps, fns }
}

fn parse_state_block(pair: pest::iterators::Pair<Rule>) -> StateBlock {
    let fields = pair.into_inner()
        .filter(|p| p.as_rule() == Rule::state_field)
        .map(|p| {
            let mut name = String::new();
            let mut type_expr = TypeExpr::Dynamic;
            let mut initial_value = None;
            for inner in p.into_inner() {
                match inner.as_rule() {
                    Rule::identifier => name = inner.as_str().to_string(),
                    Rule::type_expr => type_expr = parse_type(inner),
                    Rule::expr => initial_value = Some(parse_expr(inner)),
                    _ => {}
                }
            }
            StateField { name, type_expr, initial_value }
        })
        .collect();

    StateBlock { fields }
}
```

## 成功标准
```bash
cargo build
```
无报错。测试代码：
```witness
feature Orders {
    actor Counter {
        state {
            count: int = 0
        }
        step increment(amount: int) → result {
            this.state.count = this.state.count + amount
        }
    }
}
```
能正确解析为 `FeatureDecl { actors: [ActorDecl { ... }] }`。

## 完成后
更新 STATUS.md：步骤改为 Step 5.2
进入 [step2.md](./step2.md)
