# Step 2.1 — 统一 Runtime：eval + exec

## 上下文
读：phases/phase1/step3.md（AST 结构）

## 目标
实现统一的运行时，所有执行逻辑（step 内部、fn 内部）共用一套 eval/exec。
不重复代码。Actor 后面也复用这个 Runtime。

## 具体任务

创建 `src/runtime/mod.rs`：

```rust
use std::collections::HashMap;
use crate::parser::ast::*;

// ========== 值 ==========

#[derive(Debug, Clone)]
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

impl Value {
    pub fn to_json(&self) -> String {
        match self {
            Value::Int(n) => n.to_string(),
            Value::Float(f) => f.to_string(),
            Value::Str(s) => format!("\"{}\"", s),
            Value::Bool(b) => b.to_string(),
            Value::Null => "null".to_string(),
            Value::Dynamic { actual_type, inner, .. } => {
                format!("{{\"actual_type\":\"{}\",\"value\":{}}}", actual_type, inner.to_json())
            }
        }
    }

    pub fn type_name(&self) -> String {
        match self {
            Value::Int(_) => "int".to_string(),
            Value::Float(_) => "float".to_string(),
            Value::Str(_) => "string".to_string(),
            Value::Bool(_) => "bool".to_string(),
            Value::Null => "null".to_string(),
            Value::Dynamic { actual_type, .. } => format!("dynamic(actual={})", actual_type),
        }
    }

    pub fn as_int(&self) -> Option<i64> {
        match self {
            Value::Int(n) => Some(*n),
            Value::Dynamic { inner, .. } => inner.as_int(),
            _ => None,
        }
    }

    pub fn as_float(&self) -> Option<f64> {
        match self {
            Value::Float(f) => Some(*f),
            Value::Dynamic { inner, .. } => inner.as_float(),
            _ => None,
        }
    }

    pub fn as_bool(&self) -> Option<bool> {
        match self {
            Value::Bool(b) => Some(*b),
            Value::Dynamic { inner, .. } => inner.as_bool(),
            _ => None,
        }
    }
}

// ========== 执行事件 ==========

#[derive(Debug, Clone)]
pub struct StepEvent {
    pub feature: String,
    pub step: String,
    pub duration_us: u64,    // 微秒
}

// ========== Runtime ==========

pub struct Runtime {
    env: HashMap<String, Value>,
    pub step_events: Vec<StepEvent>,
}

impl Runtime {
    pub fn new() -> Self {
        Runtime {
            env: HashMap::new(),
            step_events: vec![],
        }
    }

    pub fn with_env(env: HashMap<String, Value>) -> Self {
        Runtime {
            env,
            step_events: vec![],
        }
    }

    // ========== 执行程序 ==========

    pub fn run_program(&mut self, program: &Program, fn_registry: &HashMap<String, &FnDecl>) {
        // 执行顶层 step
        for step in &program.steps {
            self.run_step(step, "top", fn_registry);
        }

        // 执行 feature 内的 step
        for feature in &program.features {
            for step in &feature.steps {
                self.run_step(step, &feature.name, fn_registry);
            }
        }
    }

    // ========== 执行 step ==========

    pub fn run_step(&mut self, step: &StepDecl, feature_name: &str, fn_registry: &HashMap<String, &FnDecl>) {
        let start = std::time::Instant::now();

        // 把参数加入环境（step 的参数由外部传入或默认值）
        if let Some(body) = &step.body {
            for stmt in body {
                self.exec_stmt(stmt, fn_registry);
            }
        }

        let duration = start.elapsed().as_micros() as u64;
        self.step_events.push(StepEvent {
            feature: feature_name.to_string(),
            step: step.name.clone(),
            duration_us: duration,
        });
    }

    // ========== 执行语句 ==========

    fn exec_stmt(&mut self, stmt: &Stmt, fn_registry: &HashMap<String, &FnDecl>) {
        match stmt {
            Stmt::Let { name, value, .. } => {
                let val = self.eval_expr(value, fn_registry);
                self.env.insert(name.clone(), val);
            }
            Stmt::Const { name, value, .. } => {
                let val = self.eval_expr(value, fn_registry);
                self.env.insert(name.clone(), val);
            }
            Stmt::Return(expr) => {
                let _ = self.eval_expr(expr, fn_registry);
            }
            Stmt::Assign { name, value } => {
                let val = self.eval_expr(value, fn_registry);
                self.env.insert(name.clone(), val);
            }
            Stmt::Send { target, message, fields } => {
                // Phase 5 实现，这里先占位
                let _ = (target, message, fields);
            }
            Stmt::Expr(expr) => {
                self.eval_expr(expr, fn_registry);
            }
        }
    }

    // ========== 执行函数 ==========

    fn call_fn(&mut self, fn_decl: &FnDecl, args: Vec<Value>, fn_registry: &HashMap<String, &FnDecl>) -> Value {
        // 创建新的作用域
        let mut local_env = HashMap::new();
        for (param, arg) in fn_decl.params.iter().zip(args.iter()) {
            local_env.insert(param.name.clone(), arg.clone());
        }

        // 保存当前环境，切换到函数作用域
        let saved_env = self.env.clone();
        self.env = local_env;

        // 执行函数体
        let mut return_value = Value::Null;
        for stmt in &fn_decl.body {
            self.exec_stmt(stmt, fn_registry);
            if let Stmt::Return(expr) = stmt {
                return_value = self.eval_expr(expr, fn_registry);
                break;
            }
        }

        // 恢复环境
        self.env = saved_env;
        return_value
    }

    // ========== 求值表达式 ==========

    fn eval_expr(&self, expr: &Expr, fn_registry: &HashMap<String, &FnDecl>) -> Value {
        match expr {
            Expr::Integer(n) => Value::Int(*n),
            Expr::Float(f) => Value::Float(*f),
            Expr::StringLit(s) => Value::Str(s.clone()),
            Expr::Boolean(b) => Value::Bool(*b),
            Expr::Null => Value::Null,
            Expr::Identifier(name) => {
                self.env.get(name).cloned().unwrap_or(Value::Null)
            }
            Expr::BinaryOp { op, left, right } => {
                let l = self.eval_expr(left, fn_registry);
                let r = self.eval_expr(right, fn_registry);
                self.eval_binary(op, l, r)
            }
            Expr::UnaryOp { op, expr } => {
                let v = self.eval_expr(expr, fn_registry);
                match op.as_str() {
                    "!" => Value::Bool(!v.as_bool().unwrap_or(false)),
                    "-" => match v {
                        Value::Int(n) => Value::Int(-n),
                        Value::Float(f) => Value::Float(-f),
                        _ => Value::Null,
                    },
                    _ => Value::Null,
                }
            }
            Expr::MemberAccess { object, member } => {
                let obj = self.eval_expr(object, fn_registry);
                match &obj {
                    Value::Dynamic { inner, .. } => {
                        // dynamic 对象的成员访问
                        if let Value::Str(s) = &**inner {
                            // 简化处理
                            let _ = member;
                            Value::Null
                        } else {
                            Value::Null
                        }
                    }
                    _ => Value::Null,
                }
            }
            Expr::FnCall { name, args } => {
                let arg_values: Vec<Value> = args.iter()
                    .map(|a| self.eval_expr(a, fn_registry))
                    .collect();
                
                if let Some(fn_decl) = fn_registry.get(name) {
                    // 需要可变借用 self，这里用 clone 暂时解决
                    // 后续优化：把 call_fn 独立出来
                    let fn_decl_clone = (*fn_decl).clone();
                    // 注意：这里需要 &mut self，但我们在 &self 里
                    // 实际实现时需要调整借用策略
                    let _ = (fn_decl_clone, arg_values);
                    Value::Null // 占位，实际实现需要重构
                } else {
                    Value::Null
                }
            }
        }
    }

    fn eval_binary(&self, op: &str, left: Value, right: Value) -> Value {
        match (op, left, right) {
            // int 运算
            ("+", Value::Int(a), Value::Int(b)) => Value::Int(a + b),
            ("-", Value::Int(a), Value::Int(b)) => Value::Int(a - b),
            ("*", Value::Int(a), Value::Int(b)) => Value::Int(a * b),
            ("/", Value::Int(a), Value::Int(b)) => Value::Int(a / b),
            // float 运算
            ("+", Value::Float(a), Value::Float(b)) => Value::Float(a + b),
            ("-", Value::Float(a), Value::Float(b)) => Value::Float(a - b),
            ("*", Value::Float(a), Value::Float(b)) => Value::Float(a * b),
            ("/", Value::Float(a), Value::Float(b)) => Value::Float(a / b),
            // 比较运算
            ("==", Value::Int(a), Value::Int(b)) => Value::Bool(a == b),
            ("!=", Value::Int(a), Value::Int(b)) => Value::Bool(a != b),
            ("<", Value::Int(a), Value::Int(b)) => Value::Bool(a < b),
            (">", Value::Int(a), Value::Int(b)) => Value::Bool(a > b),
            ("<=", Value::Int(a), Value::Int(b)) => Value::Bool(a <= b),
            (">=", Value::Int(a), Value::Int(b)) => Value::Bool(a >= b),
            // 逻辑运算
            ("&&", Value::Bool(a), Value::Bool(b)) => Value::Bool(a && b),
            ("||", Value::Bool(a), Value::Bool(b)) => Value::Bool(a || b),
            // dynamic 自动拆包
            ("+", Value::Dynamic { inner: l, .. }, Value::Dynamic { inner: r, .. }) => {
                self.eval_binary(op, *l.clone(), *r.clone())
            }
            ("+", Value::Dynamic { inner: l, .. }, r) => {
                self.eval_binary(op, *l.clone(), r)
            }
            ("+", l, Value::Dynamic { inner: r, .. }) => {
                self.eval_binary(op, l, *r.clone())
            }
            _ => Value::Null,
        }
    }

    // ========== 环境操作 ==========

    pub fn get(&self, name: &str) -> Option<&Value> {
        self.env.get(name)
    }

    pub fn set(&mut self, name: &str, value: Value) {
        self.env.insert(name.to_string(), value);
    }
}
```

**注意**：FnCall 中的可变借用问题需要在实际实现时解决。一种方案是把 fn_registry 改为 `Rc<FnDecl>`，另一种方案是先收集所有 fn 调用参数，再执行。这里先标记，实际实现时处理。

## 成功标准
```bash
cargo build
```
无报错即成功。

## 完成后
更新 STATUS.md：步骤改为 Step 2.2
进入 [step2.md](./step2.md)
