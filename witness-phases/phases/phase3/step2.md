# Step 3.2 — 运行时生成 JSON 文件

## 上下文
读：step3.1（@observe AST）、phases/phase2/step1（Runtime）

## 目标
运行时遇到 @observe 语句时，把表达式的值写入对应的 JSON 文件。

## 具体任务

### 1. 在 Runtime 的 exec_stmt 中处理 Observe

```rust
use std::time::{SystemTime, UNIX_EPOCH};
use std::fs;

Stmt::Observe { tag, expr } => {
    let val = self.eval_expr(expr, fn_registry);
    let ts = SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .unwrap()
        .as_millis() as u64;

    let declared_type = self.get_declared_type(expr);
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

    println!("[OBSERVE] {} → {}.json (type: {})", tag, tag, actual_type);
}
```

### 2. Value 添加 to_json_value 方法

```rust
impl Value {
    pub fn to_json_value(&self) -> serde_json::Value {
        match self {
            Value::Int(n) => serde_json::json!(n),
            Value::Float(f) => serde_json::json!(f),
            Value::Str(s) => serde_json::json!(s),
            Value::Bool(b) => serde_json::json!(b),
            Value::Null => serde_json::Value::Null,
            Value::Dynamic { actual_type, inner, .. } => {
                serde_json::json!({
                    "actual_type": actual_type,
                    "value": inner.to_json_value(),
                })
            }
        }
    }
}
```

### 3. 获取声明类型的辅助方法

```rust
impl Runtime {
    fn get_declared_type(&self, expr: &Expr) -> String {
        match expr {
            Expr::Identifier(name) => {
                // 从环境中查找变量的声明类型
                // 简化版：从 AST 中查找（实际需要更多信息）
                "unknown".to_string()
            }
            _ => "unknown".to_string(),
        }
    }
}
```

## JSON 输出格式

```json
{
  "tag": "a1b2c3",
  "value": 42,
  "declared_type": "int",
  "actual_type": "int",
  "timestamp": 1717483621000
}
```

dynamic 变量的输出：
```json
{
  "tag": "b2c3d4",
  "value": {
    "actual_type": "string",
    "value": "hello"
  },
  "declared_type": "dynamic",
  "actual_type": "dynamic(actual=string)",
  "timestamp": 1717483621000
}
```

## 成功标准
```bash
cargo run
ls *.json
cat a1b2c3.json
```
能看到 JSON 文件，内容格式正确。

## 完成后
更新 STATUS.md：步骤改为 Step 3.3
进入 [step3.md](./step3.md)
