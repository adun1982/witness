# Step 4.2 — @observe JSON 记录 declared_type 和 actual_type

## 上下文
读：step4.1（DynamicValue）、phases/phase3/step2（@observe 运行时）

## 目标
@observe 的 JSON 同时记录 declared_type 和 actual_type。
AI 可以通过这两个字段判断 dynamic 是否可以固化。

## 具体任务

### 1. 更新 @observe 的 JSON 输出

```rust
Stmt::Observe { tag, expr } => {
    let val = self.eval_expr(expr, fn_registry);
    let ts = SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .unwrap()
        .as_millis() as u64;

    // 获取 declared_type 和 actual_type
    let declared_type = self.get_declared_type_for_observe(expr);
    let actual_type = val.type_name();

    let json = serde_json::json!({
        "tag": tag,
        "value": val.to_json_value(),
        "declared_type": declared_type,
        "actual_type": actual_type,
        "timestamp": ts,
    });

    let filename = format!("{}.json", tag);
    fs::write(&filename, serde_json::to_string_pretty(&json).unwrap())
        .expect(&format!("无法写入 {}", filename));
}
```

### 2. 实现 get_declared_type_for_observe

需要从 AST 中查找变量的声明类型。运行时需要额外的信息：

```rust
/// 在 Runtime 中维护变量声明类型映射
pub struct Runtime {
    env: HashMap<String, Value>,
    declared_types: HashMap<String, TypeExpr>,  // 新增
    pub step_events: Vec<StepEvent>,
    log: Option<TextLog>,
}

/// 获取 @observe 目标的声明类型
fn get_declared_type_for_observe(&self, expr: &Expr) -> String {
    match expr {
        Expr::Identifier(name) => {
            // 从 declared_types 中查找
            match self.declared_types.get(name) {
                Some(TypeExpr::Dynamic) => "dynamic".to_string(),
                Some(TypeExpr::Int) => "int".to_string(),
                Some(TypeExpr::Float) => "float".to_string(),
                Some(TypeExpr::String) => "string".to_string(),
                Some(TypeExpr::Bool) => "bool".to_string(),
                Some(TypeExpr::Void) => "void".to_string(),
                Some(TypeExpr::Array(inner)) => format!("Array<{}>", inner.type_name()),
                None => "unknown".to_string(),
            }
        }
        _ => "expression".to_string(),
    }
}
```

### 3. 在变量声明时记录类型

```rust
Stmt::Let { name, type_expr, value } => {
    let val = self.eval_expr(value, fn_registry);
    let final_val = match type_expr {
        Some(TypeExpr::Dynamic) => val.as_dynamic(),
        _ => val,
    };
    self.env.insert(name.clone(), final_val);

    // 记录声明类型
    if let Some(te) = type_expr {
        self.declared_types.insert(name.clone(), te.clone());
    }
}
```

### 4. JSON 输出格式

**int 变量：**
```json
{
  "tag": "obs1",
  "value": 42,
  "declared_type": "int",
  "actual_type": "int",
  "timestamp": 1717483621000
}
```

**dynamic 变量：**
```json
{
  "tag": "obs2",
  "value": "hello",
  "declared_type": "dynamic",
  "actual_type": "string",
  "timestamp": 1717483621000
}
```

**AI 的判断逻辑：**
- `declared_type == actual_type` → 类型已明确，不用管
- `declared_type == "dynamic", actual_type == "string"` → 可以固化，提议改成 `string`
- `declared_type == "dynamic", actual_type` 每次不一样 → 不能固化，保持 dynamic

## 成功标准
```bash
cargo build
```
无报错即成功。

## 完成后
更新 STATUS.md：步骤改为 Step 4.3
进入 [test.md](./test.md)
