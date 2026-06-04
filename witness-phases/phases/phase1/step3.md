# Step 1.3 — 构建 AST 数据结构

## 上下文
读：SPEC.md 第三章（三层结构）、第五章（类型系统）

## 目标
用 Rust 的 enum 和 struct 定义 AST 节点，对应 Witness 的 feature/step/fn 三层结构。

## 具体任务

创建 `src/parser/ast.rs`：

```rust
use serde::{Deserialize, Serialize};

// ========== 类型 ==========

#[derive(Debug, Serialize, Deserialize, Clone, PartialEq)]
pub enum TypeExpr {
    Int,
    Float,
    String,
    Bool,
    Dynamic,
    Void,
    Array(Box<TypeExpr>),
}

// ========== 参数 ==========

#[derive(Debug, Serialize, Deserialize, Clone)]
pub struct Param {
    pub name: String,
    pub type_expr: Option<TypeExpr>,
}

// ========== 表达式 ==========

#[derive(Debug, Serialize, Deserialize, Clone)]
pub enum Expr {
    Integer(i64),
    Float(f64),
    StringLit(String),
    Boolean(bool),
    Null,
    Identifier(String),
    BinaryOp {
        op: String,
        left: Box<Expr>,
        right: Box<Expr>,
    },
    UnaryOp {
        op: String,
        expr: Box<Expr>,
    },
    MemberAccess {
        object: Box<Expr>,
        member: String,
    },
    FnCall {
        name: String,
        args: Vec<Expr>,
    },
}

// ========== 语句 ==========

#[derive(Debug, Serialize, Deserialize, Clone)]
pub enum Stmt {
    Let {
        name: String,
        type_expr: Option<TypeExpr>,
        value: Expr,
    },
    Const {
        name: String,
        type_expr: Option<TypeExpr>,
        value: Expr,
    },
    Return(Expr),
    Assign {
        name: String,
        value: Expr,
    },
    Send {
        target: String,
        message: String,
        fields: Vec<(String, Expr)>,
    },
    Expr(Expr),
}

// ========== 注解 ==========

#[derive(Debug, Serialize, Deserialize, Clone)]
pub struct Annotation {
    pub name: String,
    pub value: Option<String>,
}

impl Annotation {
    pub fn is_observe(&self) -> bool {
        self.name == "observe"
    }
    
    pub fn is_lock(&self) -> bool {
        self.name == "lock"
    }
    
    pub fn observe_tag(&self) -> Option<&str> {
        if self.name == "observe" {
            self.value.as_deref()
        } else {
            None
        }
    }
}

// ========== 函数 ==========

#[derive(Debug, Serialize, Deserialize, Clone)]
pub struct FnDecl {
    pub annotations: Vec<Annotation>,
    pub name: String,
    pub params: Vec<Param>,
    pub return_type: Option<TypeExpr>,
    pub body: Vec<Stmt>,
}

impl FnDecl {
    pub fn is_locked(&self) -> bool {
        self.annotations.iter().any(|a| a.is_lock())
    }
}

// ========== step ==========

#[derive(Debug, Serialize, Deserialize, Clone)]
pub struct StepDecl {
    pub annotations: Vec<Annotation>,
    pub name: String,
    pub params: Vec<Param>,
    pub output: Option<String>,      // → output_name
    pub return_type: Option<TypeExpr>,
    pub body: Option<Vec<Stmt>>,
}

impl StepDecl {
    pub fn observes(&self) -> Vec<(&str, &Expr)> {
        // 从 body 中提取 @observe 标记的表达式
        // 这个在解析时处理，这里只是占位
        vec![]
    }
}

// ========== feature ==========

#[derive(Debug, Serialize, Deserialize, Clone)]
pub struct FeatureDecl {
    pub name: String,
    pub steps: Vec<StepDecl>,
    pub fns: Vec<FnDecl>,
}

// ========== 程序 ==========

#[derive(Debug, Serialize, Deserialize, Clone)]
pub struct Program {
    pub features: Vec<FeatureDecl>,
    pub fns: Vec<FnDecl>,        // 顶层 fn
    pub steps: Vec<StepDecl>,    // 顶层 step（小项目可省略 feature）
}
```

## 成功标准
```bash
cargo build
```
无报错即成功。

## 完成后
更新 STATUS.md：步骤改为 Step 1.4
进入 [step4.md](./step4.md)
