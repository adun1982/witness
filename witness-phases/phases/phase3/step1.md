# Step 3.1 — @observe 语法解析和 AST

## 上下文
读：phases/phase1/step2.md（pest 语法规则）、phases/phase1/step3.md（AST 结构）

## 目标
@observe 作为一种特殊的语句出现在 step/fn 内部。
语法：`@observe("tag", expr)`

## 具体任务

### 1. 更新 pest 语法

在 `src/parser/witness.pest` 中添加：

```pest
// @observe 是一种语句
observe_stmt = { "@observe" ~ "(" ~ string ~ "," ~ expr ~ ")" }
```

在 stmt 规则中加入 observe_stmt：
```pest
stmt = { let_decl | const_decl | return_stmt | assign_stmt | send_stmt | observe_stmt | expr }
```

### 2. 更新 AST

在 `src/parser/ast.rs` 的 Stmt enum 中添加：

```rust
pub enum Stmt {
    // ... 已有的
    Observe {
        tag: String,
        expr: Expr,
    },
}
```

### 3. 更新解析器

在 `src/parser/mod.rs` 的 parse_stmt 中添加 observe 的处理：

```rust
Rule::observe_stmt => {
    let mut inner = pair.into_inner();
    let tag = inner.next().unwrap().as_str().trim_matches('"').to_string();
    let expr = parse_expr(inner.next().unwrap());
    Stmt::Observe { tag, expr }
}
```

## 成功标准
```bash
cargo build
```
无报错。测试代码：
```witness
step test(): void {
    let x: int = 42
    @observe("tag1", x)
}
```
能正确解析为 `Stmt::Observe { tag: "tag1", expr: Expr::Identifier("x") }`。

## 完成后
更新 STATUS.md：步骤改为 Step 3.2
进入 [step2.md](./step2.md)
