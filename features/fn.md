# fn（函数）

## 是什么
fn 是**复用单元**，不是执行单元。执行是 step 的事，fn 只负责封装可复用的计算逻辑。

## 语法

```witness
// 完整标注
fn add(a: int, b: int): int {
    return a + b
}

// 参数类型可省略
fn process(data): void {
    // ...
}

// void 可省略
fn log(msg: string) {
    // ...
}

// 泛型
fn first<T>(arr: Array<T>): T { ... }

// 附加标注
@version(a3f8c2)
@doc("处理特殊折扣订单")
@lock
fn 特殊订单处理(订单号: string): void {
    // ...
}
```

## 语义

- fn 内部只有计算逻辑，不可以出现 step
- fn 可以调用其他 fn
- 参数类型省略时，运行时记录实际参数类型
- 返回类型省略时，运行时观察实际返回值
- 编译时为每个 fn 生成内容哈希，供 @version 使用

## 与其他功能的交互

**与 step：** fn 被 step 调用，fn 是黑盒，step 是白盒。fn 内部不能有 step，见 [three-layers.md](three-layers.md)。

**与 @observe：** @observe 可以出现在 fn 内部，AI 需要深挖 fn 内部的值时使用，见 [observe.md](observe.md)。

**与 @lock：** fn 可以被 @lock 标记，AI 修改前需要协商，见 [lock.md](lock.md)。

**与 @version + @doc：** fn 可以绑定版本哈希和文档说明，见 [version.md](version.md)。

## 已决定

**关键字用 fn，不是 function**
- 理由：少 6 个字符，乘以整个代码库的出现次数是真实的上下文开销。对 AI 来说 token 数量是实际成本。

**参数类型和返回类型均可省略**
- 理由：渐进式精确原则。不标注不是错误，是开发者选择付出更高的 AI 推理成本换取更少的书写量。

**void 存在且可省略**
- 理由：写 void 让 AI 零推断——明确知道无返回值。不写也合法，运行时自动观察。两种都有意义，不强制。

**fn 内部不可有 step**
- 理由：见 [three-layers.md](three-layers.md) 的对应决定。

## 未决定

- 暂无
