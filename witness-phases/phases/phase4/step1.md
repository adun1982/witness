# Step 4.1 — DynamicValue 运行时实现

## 上下文
读：SPEC.md 第五章（dynamic）、phases/phase2/step1（Runtime Value enum）

## 目标
当变量声明为 dynamic 时，运行时把值包装为 `Value::Dynamic`，记录实际类型。
dynamic 变量参与运算时，自动拆包使用内部值。

## 具体任务

### 1. Value::Dynamic 已在 Phase 2 定义

回顾 Phase 2 的定义：
```rust
pub enum Value {
    Int(i64),
    Float(f64),
    Str(String),
    Bool(bool),
    Null,
    Dynamic {
        declared_type: String,    // "dynamic"
        actual_type: String,      // 运行时实际类型
        inner: Box<Value>,        // 实际值
    },
}
```

### 2. 创建 dynamic 值的辅助方法

```rust
impl Value {
    /// 把一个值包装为 dynamic
    pub fn as_dynamic(self) -> Value {
        let actual_type = self.type_name();
        Value::Dynamic {
            declared_type: "dynamic".to_string(),
            actual_type,
            inner: Box::new(self),
        }
    }

    /// 拆包 dynamic 值，获取内部值
    pub fn unwrap_dynamic(&self) -> &Value {
        match self {
            Value::Dynamic { inner, .. } => inner,
            _ => self,
        }
    }

    /// 获取声明类型（用于 @observe）
    pub fn declared_type_name(&self) -> String {
        match self {
            Value::Dynamic { declared_type, .. } => declared_type.clone(),
            _ => self.type_name(),
        }
    }
}
```

### 3. 更新 Runtime 的变量赋值逻辑

当 AST 中变量声明为 `dynamic` 类型时，自动包装：

```rust
// 在 exec_stmt 中
Stmt::Let { name, type_expr, value } => {
    let val = self.eval_expr(value, fn_registry);
    // 如果声明为 dynamic，包装为 DynamicValue
    let final_val = match type_expr {
        Some(TypeExpr::Dynamic) => val.as_dynamic(),
        _ => val,
    };
    self.env.insert(name.clone(), final_val);
}
```

### 4. dynamic 参与运算

Phase 2 的 `eval_binary` 已经处理了 dynamic 的自动拆包：
```rust
// dynamic 自动拆包参与运算
("+", Value::Dynamic { inner: l, .. }, Value::Dynamic { inner: r, .. }) => {
    self.eval_binary(op, *l.clone(), *r.clone())
}
("+", Value::Dynamic { inner: l, .. }, r) => {
    self.eval_binary(op, *l.clone(), r)
}
("+", l, Value::Dynamic { inner: r, .. }) => {
    self.eval_binary(op, l, *r.clone())
}
```

## 成功标准
```bash
cargo build
```
无报错即成功。

## 完成后
更新 STATUS.md：步骤改为 Step 4.2
进入 [step2.md](./step2.md)
