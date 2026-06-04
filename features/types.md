# 类型系统

## 是什么
Witness 的类型系统是渐进式的：类型标注不是强制规则，是性能优化。越清晰，AI 的推理成本越低。这不是渐进式安全（TS 的方向），是**渐进式 AI 效率**。

## 基础类型

| 类型 | 说明 |
|------|------|
| `int` | 整数，与 float 严格区分，不允许隐式转换 |
| `float` | 浮点数 |
| `string` | 字符串，可变 |
| `bool` | 布尔值 |
| `null` | 唯一空值，无 undefined，必须显式声明才能为 null |
| `Array<T>` | 长度可变，支持泛型 |
| `dynamic` | 占位类型，见 [dynamic.md](dynamic.md) |

## 语法

```witness
// 变量声明
let x = 1              // 可变，类型推断
let x: int = 1         // 可变，显式类型
const PI: float = 3.14 // 常量

// 泛型
fn first<T>(arr: Array<T>): T { ... }

// 枚举，可携带数据
enum Result {
    Success(data),
    Error(message)
}
```

## 与其他功能的交互

**与 dynamic：** dynamic 是类型系统的一部分，但有独立的设计细节，见 [dynamic.md](dynamic.md)。

**与 fn：** fn 的参数和返回值类型都来自这里，可选标注，见 [fn.md](fn.md)。

## 已决定

**int 和 float 严格区分，不允许隐式转换**
- 理由：隐式转换是歧义的来源，AI 生成代码时容易写出隐式转换的代码。严格区分让类型行为可预测。

**只有 null，无 undefined**
- 理由：两个空值概念制造歧义（JS 的前车之鉴）。null 必须显式声明才能使用，防止意外空值传播。

**string 可变**
- 理由：不可变字符串增加语言复杂度，对可观测性目标没有贡献。

**Array 长度可变，无固定长度数组**
- 理由：固定长度数组在系统级语言有优化价值，Witness 不是系统级语言，引入这个区分只增加歧义。

**let 可变，const 常量**
- 理由：与主流语言一致，降低认知负担。

**支持泛型**
- 理由：没有泛型无法写出 `fn first<T>(arr: Array<T>): T` 这类基础工具函数，语言表达力不足。

**支持枚举且可携带数据**
- 理由：错误处理需要 `Result { Success(data), Error(message)}` 这样的结构，没有携带数据的枚举就只能用 dynamic 绕，增加歧义。

## 未决定

- 见 OPEN.md Q-001：控制流语法（if/else/loop 还没定义）
- 见 OPEN.md Q-002：错误处理约定（Result enum 的使用规范）
