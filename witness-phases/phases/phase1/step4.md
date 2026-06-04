# Step 1.4 — 解析器把代码变成 AST

## 上下文
读：step2.md（语法规则）、step3.md（AST 结构）

## 目标
把 pest 解析出来的语法树，转换成我们定义的 AST 结构。
关键：正确处理 feature/step/fn 三层、运算符优先级、中文标识符、成员访问。

## 具体任务

创建 `src/parser/mod.rs`：

```rust
use pest::Parser;
use pest_derive::Parser;
use crate::parser::ast::*;

#[derive(Parser)]
#[grammar = "parser/witness.pest"]
pub struct WitnessParser;

pub fn parse(source: &str) -> Result<Program, String> {
    let pairs = WitnessParser::parse(Rule::program, source)
        .map_err(|e| e.to_string())?;

    let mut features = vec![];
    let mut fns = vec![];
    let mut steps = vec![];

    for pair in pairs {
        match pair.as_rule() {
            Rule::feature_decl => features.push(parse_feature(pair)),
            Rule::fn_decl => fns.push(parse_fn_decl(pair)),
            Rule::step_decl => steps.push(parse_step_decl(pair)),
            _ => {}
        }
    }

    Ok(Program { features, fns, steps })
}

fn parse_feature(pair: pest::iterators::Pair<Rule>) -> FeatureDecl {
    let mut name = String::new();
    let mut steps = vec![];
    let mut fns = vec![];

    for inner in pair.into_inner() {
        match inner.as_rule() {
            Rule::identifier => name = inner.as_str().to_string(),
            Rule::step_decl => steps.push(parse_step_decl(inner)),
            Rule::fn_decl => fns.push(parse_fn_decl(inner)),
            _ => {}
        }
    }

    FeatureDecl { name, steps, fns }
}

fn parse_step_decl(pair: pest::iterators::Pair<Rule>) -> StepDecl {
    let mut annotations = vec![];
    let mut name = String::new();
    let mut params = vec![];
    let mut output = None;
    let mut return_type = None;
    let mut body = None;

    for inner in pair.into_inner() {
        match inner.as_rule() {
            Rule::annotation => annotations.push(parse_annotation(inner)),
            Rule::identifier => {
                // 第一个 identifier 是 step 名
                if name.is_empty() {
                    name = inner.as_str().to_string();
                }
            }
            Rule::param_list => params = parse_params(inner),
            Rule::type_expr => return_type = Some(parse_type(inner)),
            Rule::block => body = Some(parse_block(inner)),
            _ => {}
        }
    }

    // 检查是否有 → output（从 pest 规则中解析）
    // 注意：→ 符号的处理需要在 pest 规则中配合

    StepDecl { annotations, name, params, output, return_type, body }
}

fn parse_fn_decl(pair: pest::iterators::Pair<Rule>) -> FnDecl {
    let mut annotations = vec![];
    let mut name = String::new();
    let mut params = vec![];
    let mut return_type = None;
    let mut body = vec![];

    for inner in pair.into_inner() {
        match inner.as_rule() {
            Rule::annotation => annotations.push(parse_annotation(inner)),
            Rule::identifier => name = inner.as_str().to_string(),
            Rule::param_list => params = parse_params(inner),
            Rule::type_expr => return_type = Some(parse_type(inner)),
            Rule::block => body = parse_block(inner),
            _ => {}
        }
    }

    FnDecl { annotations, name, params, return_type, body }
}

fn parse_annotation(pair: pest::iterators::Pair<Rule>) -> Annotation {
    let mut name = String::new();
    let mut value = None;
    for inner in pair.into_inner() {
        match inner.as_rule() {
            Rule::identifier => name = inner.as_str().to_string(),
            Rule::string => value = Some(inner.as_str().trim_matches('"').to_string()),
            _ => {}
        }
    }
    Annotation { name, value }
}

fn parse_params(pair: pest::iterators::Pair<Rule>) -> Vec<Param> {
    pair.into_inner().map(|p| {
        let mut name = String::new();
        let mut type_expr = None;
        for inner in p.into_inner() {
            match inner.as_rule() {
                Rule::identifier => name = inner.as_str().to_string(),
                Rule::type_expr => type_expr = Some(parse_type(inner)),
                _ => {}
            }
        }
        Param { name, type_expr }
    }).collect()
}

fn parse_type(pair: pest::iterators::Pair<Rule>) -> TypeExpr {
    let inner = pair.into_inner().next().unwrap();
    match inner.as_rule() {
        Rule::type_int => TypeExpr::Int,
        Rule::type_float => TypeExpr::Float,
        Rule::type_string => TypeExpr::String,
        Rule::type_bool => TypeExpr::Bool,
        Rule::type_dynamic => TypeExpr::Dynamic,
        Rule::type_void => TypeExpr::Void,
        Rule::type_array => {
            let inner_type = parse_type(inner.into_inner().next().unwrap());
            TypeExpr::Array(Box::new(inner_type))
        }
        _ => TypeExpr::Dynamic,
    }
}

fn parse_block(pair: pest::iterators::Pair<Rule>) -> Vec<Stmt> {
    pair.into_inner().map(parse_stmt).collect()
}

fn parse_stmt(pair: pest::iterators::Pair<Rule>) -> Stmt {
    let inner = pair.into_inner().next().unwrap();
    match inner.as_rule() {
        Rule::return_stmt => {
            let expr = parse_expr(inner.into_inner().next().unwrap());
            Stmt::Return(expr)
        }
        Rule::let_decl => parse_let(inner, false),
        Rule::const_decl => parse_let(inner, true),
        Rule::assign_stmt => {
            let mut parts = inner.into_inner();
            let name = parts.next().unwrap().as_str().to_string();
            let value = parse_expr(parts.next().unwrap());
            Stmt::Assign { name, value }
        }
        Rule::send_stmt => parse_send(inner),
        _ => Stmt::Expr(parse_expr(inner)),
    }
}

fn parse_let(pair: pest::iterators::Pair<Rule>, is_const: bool) -> Stmt {
    let mut name = String::new();
    let mut type_expr = None;
    let mut value = Expr::Null;
    for inner in pair.into_inner() {
        match inner.as_rule() {
            Rule::identifier => name = inner.as_str().to_string(),
            Rule::type_expr => type_expr = Some(parse_type(inner)),
            Rule::expr => value = parse_expr(inner),
            _ => {}
        }
    }
    if is_const {
        Stmt::Const { name, type_expr, value }
    } else {
        Stmt::Let { name, type_expr, value }
    }
}

fn parse_send(pair: pest::iterators::Pair<Rule>) -> Stmt {
    let mut target = String::new();
    let mut message = String::new();
    let mut fields = vec![];

    for inner in pair.into_inner() {
        match inner.as_rule() {
            Rule::identifier => {
                if target.is_empty() {
                    target = inner.as_str().to_string();
                } else if message.is_empty() {
                    message = inner.as_str().to_string();
                }
            }
            Rule::expr => {
                // 消息字段值（简化处理）
            }
            _ => {}
        }
    }

    Stmt::Send { target, message, fields }
}

// ========== 表达式解析（支持运算符优先级）==========

fn parse_expr(pair: pest::iterators::Pair<Rule>) -> Expr {
    // pest 的分层规则已经处理了优先级
    // 我们只需要递归解析每一层
    let inner = pair.into_inner().next().unwrap();
    parse_or_expr(inner)
}

fn parse_or_expr(pair: pest::iterators::Pair<Rule>) -> Expr {
    let mut parts = pair.into_inner();
    let mut left = parse_and_expr(parts.next().unwrap());
    while let Some(op) = parts.next() {
        let right = parse_and_expr(parts.next().unwrap());
        left = Expr::BinaryOp {
            op: op.as_str().to_string(),
            left: Box::new(left),
            right: Box::new(right),
        };
    }
    left
}

fn parse_and_expr(pair: pest::iterators::Pair<Rule>) -> Expr {
    let mut parts = pair.into_inner();
    let mut left = parse_eq_expr(parts.next().unwrap());
    while let Some(op) = parts.next() {
        let right = parse_eq_expr(parts.next().unwrap());
        left = Expr::BinaryOp {
            op: op.as_str().to_string(),
            left: Box::new(left),
            right: Box::new(right),
        };
    }
    left
}

fn parse_eq_expr(pair: pest::iterators::Pair<Rule>) -> Expr {
    let mut parts = pair.into_inner();
    let mut left = parse_cmp_expr(parts.next().unwrap());
    while let Some(op) = parts.next() {
        let right = parse_cmp_expr(parts.next().unwrap());
        left = Expr::BinaryOp {
            op: op.as_str().to_string(),
            left: Box::new(left),
            right: Box::new(right),
        };
    }
    left
}

fn parse_cmp_expr(pair: pest::iterators::Pair<Rule>) -> Expr {
    let mut parts = pair.into_inner();
    let mut left = parse_add_expr(parts.next().unwrap());
    while let Some(op) = parts.next() {
        let right = parse_add_expr(parts.next().unwrap());
        left = Expr::BinaryOp {
            op: op.as_str().to_string(),
            left: Box::new(left),
            right: Box::new(right),
        };
    }
    left
}

fn parse_add_expr(pair: pest::iterators::Pair<Rule>) -> Expr {
    let mut parts = pair.into_inner();
    let mut left = parse_mul_expr(parts.next().unwrap());
    while let Some(op) = parts.next() {
        let right = parse_mul_expr(parts.next().unwrap());
        left = Expr::BinaryOp {
            op: op.as_str().to_string(),
            left: Box::new(left),
            right: Box::new(right),
        };
    }
    left
}

fn parse_mul_expr(pair: pest::iterators::Pair<Rule>) -> Expr {
    let mut parts = pair.into_inner();
    let mut left = parse_unary_expr(parts.next().unwrap());
    while let Some(op) = parts.next() {
        let right = parse_unary_expr(parts.next().unwrap());
        left = Expr::BinaryOp {
            op: op.as_str().to_string(),
            left: Box::new(left),
            right: Box::new(right),
        };
    }
    left
}

fn parse_unary_expr(pair: pest::iterators::Pair<Rule>) -> Expr {
    let mut inner = pair.into_inner();
    let first = inner.next().unwrap();
    
    match first.as_rule() {
        Rule::postfix_expr => parse_postfix_expr(first),
        _ => {
            // unary operator
            let op = first.as_str().to_string();
            let expr = parse_postfix_expr(inner.next().unwrap());
            Expr::UnaryOp { op, expr: Box::new(expr) }
        }
    }
}

fn parse_postfix_expr(pair: pest::iterators::Pair<Rule>) -> Expr {
    let mut inner = pair.into_inner();
    let first = inner.next().unwrap();
    let mut expr = parse_primary(first);

    for part in inner {
        match part.as_rule() {
            Rule::identifier => {
                expr = Expr::MemberAccess {
                    object: Box::new(expr),
                    member: part.as_str().to_string(),
                };
            }
            _ => {}
        }
    }
    expr
}

fn parse_primary(pair: pest::iterators::Pair<Rule>) -> Expr {
    match pair.as_rule() {
        Rule::integer => Expr::Integer(pair.as_str().parse().unwrap()),
        Rule::float => Expr::Float(pair.as_str().parse().unwrap()),
        Rule::string => Expr::StringLit(pair.as_str().trim_matches('"').to_string()),
        Rule::boolean => Expr::Boolean(pair.as_str() == "true"),
        Rule::null => Expr::Null,
        Rule::fn_call => {
            let mut inner = pair.into_inner();
            let name = inner.next().unwrap().as_str().to_string();
            let args = if let Some(arg_list) = inner.next() {
                arg_list.into_inner().map(parse_expr).collect()
            } else {
                vec![]
            };
            Expr::FnCall { name, args }
        }
        Rule::member_access => {
            let mut parts: Vec<String> = pair.into_inner()
                .map(|p| p.as_str().to_string())
                .collect();
            // a.b.c → MemberAccess(MemberAccess(Identifier("a"), "b"), "c")
            let first = parts.remove(0);
            let mut expr = Expr::Identifier(first);
            for member in parts {
                expr = Expr::MemberAccess {
                    object: Box::new(expr),
                    member,
                };
            }
            expr
        }
        Rule::identifier => Expr::Identifier(pair.as_str().to_string()),
        Rule::expr => parse_expr(pair),
        _ => Expr::Null,
    }
}
```

更新 `src/main.rs`：

```rust
mod parser;

use std::fs;

fn main() {
    let source = fs::read_to_string("examples/hello.wit")
        .expect("找不到 examples/hello.wit");

    match parser::parse(&source) {
        Ok(ast) => {
            let json = serde_json::to_string_pretty(&ast).unwrap();
            println!("{}", json);
        }
        Err(e) => {
            eprintln!("解析错误: {}", e);
        }
    }
}
```

## 成功标准
```bash
cargo run
```

输出包含 features、steps、fns 的 AST JSON。

## 完成后
更新 STATUS.md：步骤改为 Step 1.5
进入 [test.md](./test.md)
