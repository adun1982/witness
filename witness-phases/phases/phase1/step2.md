# Step 1.2 — 定义语法规则（pest）

## 上下文
读：SPEC.md 第三章（三层结构）、第五章（类型系统）、第六章（函数）、第七章（@ 系列）

## 目标
用 pest 的 PEG 语法，把 Witness 的语法规则写成机器可读的格式。
关键：支持中文标识符、运算符优先级、成员访问、feature/step/fn 三层。

## 具体任务

创建 `src/parser/witness.pest`：

### 基础元素
```pest
WHITESPACE = _{ " " | "\t" | "\n" | "\r" }
COMMENT    = _{ "//" ~ (!"\n" ~ ANY)* }

// 支持中文标识符：alpha 包含 Unicode 字母
identifier = @{ !keyword ~ (alpha) ~ (alpha | digit | "_")* }

integer    = @{ ASCII_DIGIT+ }
float      = @{ ASCII_DIGIT+ ~ "." ~ ASCII_DIGIT+ }
string     = @{ "\"" ~ (!"\"" ~ ANY)* ~ "\"" }
boolean    = { "true" | "false" }
null       = { "null" }

keyword    = { "feature" | "step" | "fn" | "let" | "const" | "return" | "actor" | "state" | "send" | "on" | "if" | "else" | "while" | "dynamic" | "void" | "true" | "false" | "null" }
```

### 类型
```pest
type_int     = { "int" }
type_float   = { "float" }
type_string  = { "string" }
type_bool    = { "bool" }
type_dynamic = { "dynamic" }
type_void    = { "void" }
type_array   = { "Array" ~ "<" ~ type_expr ~ ">" }
type_expr    = { type_array | type_int | type_float | type_string | type_bool | type_dynamic | type_void }
```

### 变量声明
```pest
let_decl   = { "let" ~ identifier ~ (":" ~ type_expr)? ~ "=" ~ expr }
const_decl = { "const" ~ identifier ~ (":" ~ type_expr)? ~ "=" ~ expr }
```

### 注解（@ 系列）
```pest
annotation = { "@" ~ identifier ~ ("(" ~ string ~ ")")? }
```

### 表达式（分层实现运算符优先级）
```pest
// 从低到高：|| → && → == != → < > <= >= → + - → * / → unary → primary
expr       = { or_expr }

or_expr    = { and_expr ~ ("||" ~ and_expr)* }
and_expr   = { eq_expr ~ ("&&" ~ eq_expr)* }
eq_expr    = { cmp_expr ~ (("==" | "!=") ~ cmp_expr)* }
cmp_expr   = { add_expr ~ (("<" | ">" | "<=" | ">=") ~ add_expr)* }
add_expr   = { mul_expr ~ (("+" | "-") ~ mul_expr)* }
mul_expr   = { unary_expr ~ (("*" | "/") ~ unary_expr)* }
unary_expr = { ("!" | "-")? ~ postfix_expr }

// 成员访问和函数调用
postfix_expr = { primary ~ ("." ~ identifier ~ ("(" ~ arg_list? ~ ")")? | "." ~ identifier)* }
// 简化版：先支持 identifier.identifier 和 fn_call
// this.state.count → member access
// checkSchema(data) → function call

primary    = { integer | float | string | boolean | null | fn_call | member_access | identifier | "(" ~ expr ~ ")" }

fn_call    = { identifier ~ "(" ~ arg_list? ~ ")" }
member_access = { identifier ~ ("." ~ identifier)+ }

arg_list   = { expr ~ ("," ~ expr)* }
```

### 函数
```pest
param      = { identifier ~ (":" ~ type_expr)? }
param_list = { param ~ ("," ~ param)* }
fn_decl    = { annotation* ~ "fn" ~ identifier ~ "(" ~ param_list? ~ ")" ~ (":" ~ type_expr)? ~ block }
```

### step
```pest
// step name(params) → output { body }
// step name(params): void
step_decl  = { annotation* ~ "step" ~ identifier ~ "(" ~ param_list? ~ ")" ~ ("→" | "->") ~ identifier ~ block
             | annotation* ~ "step" ~ identifier ~ "(" ~ param_list? ~ ")" ~ (":" ~ type_expr)? ~ block?
             }
```

### feature
```pest
feature_decl = { "feature" ~ identifier ~ "{" ~ (step_decl | fn_decl)* ~ "}" }
```

### 语句
```pest
return_stmt = { "return" ~ expr }
assign_stmt = { identifier ~ "=" ~ expr }
send_stmt   = { "send" ~ identifier ~ "." ~ identifier ~ "{" ~ (identifier ~ ":" ~ expr ~ ("," ~ identifier ~ ":" ~ expr)*)? ~ "}" }

stmt = { let_decl | const_decl | return_stmt | assign_stmt | send_stmt | expr }
block = { "{" ~ stmt* ~ "}" }
```

### 程序入口
```pest
// 程序 = feature 列表 + 顶层 fn + 顶层 step（小项目可省略 feature）
program = { SOI ~ (feature_decl | fn_decl | step_decl)* ~ EOI }
```

## 成功标准
```bash
cargo build
```
无报错即成功。pest 文件语法错误会在编译时报出。

## 完成后
更新 STATUS.md：步骤改为 Step 1.3
进入 [step3.md](./step3.md)
