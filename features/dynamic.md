# dynamic 类型

## 是什么
`dynamic` 不是 `any`。`any` 是**放弃类型**，`dynamic` 是**占位符**——"我暂时不知道类型，先占着，等 AI 观测后再固化"。

## 语法

```witness
let data: dynamic = apiCall()   // 类型暂时未知

step validate(data: dynamic) → validated {
    @observe("45454AX", data)   // AI 加这行来观测实际类型
    validated = checkSchema(data)
}
```

## 语义

**dynamic 的生命周期：**
```
第一天：let data: dynamic = apiCall()    // 开发者写，类型未知
         ↓ AI 加 @observe，运行几次
第二天：let data: string = apiCall()     // AI 发现每次都是 string，固化了
```

**@observe 对 dynamic 变量的 JSON 输出：**
```json
{
  "declared_type": "dynamic",
  "actual_type": "string",
  "value": "hello",
  "timestamp": 1717483621000
}
```

**AI 的判断逻辑：**
- `actual_type` 每次运行都一样 → 提议把 dynamic 固化为具体类型
- `actual_type` 每次运行不同 → 保持 dynamic，这个变量确实是多态的

## 与其他功能的交互

**与 @observe：** dynamic 变量被 @observe 时，JSON 必须同时输出 declared_type 和 actual_type，这是强制行为，见 [observe.md](observe.md)。

**与 @lock：** AI 提议把 @lock 代码内的 dynamic 固化为具体类型时，同样需要走协商流程，不能直接改，见 [lock.md](lock.md)。

**与 fn：** fn 的参数可以声明为 dynamic，运行时记录实际传入的类型，见 [fn.md](fn.md)。

## 已决定

**dynamic 是占位符，不是 any**
- 理由：any 向 AI 传递的信号是"别管类型"，dynamic 传递的信号是"类型未知，需要你去观测"。语义完全不同，不能混用同一个词。
- 放弃的方案：用 any。会让 AI 认为"这里不需要关注类型"，错失 AI 主动固化类型的机会。

**@observe 对 dynamic 额外记录 actual_type**
- 理由：AI 看到 declared_type == dynamic 时，需要知道实际类型才能决定是否固化。这个信息必须自动提供，不能靠 AI 在 JSON 里猜。

**dynamic 是渐进式精确的起点，不是终态**
- 理由：dynamic 的设计目标是最终消失——AI 观测后固化为具体类型。如果一个变量保持 dynamic，是因为它确实是多态的，不是因为没人管它。

## 未决定

- 暂无
