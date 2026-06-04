# @lock

## 是什么
防止 AI 在人类不知情的情况下修改关键代码。@lock 标记的符号，内容哈希被记录在 lock 文件里，任何修改都会导致编译报错。

## 语法

```witness
// 锁定常量
@lock
const 特殊订单列表 = ['YY03001-260321-0041', 'YY13901-260326-0010']

// 锁定函数
@lock
fn 核心结算逻辑(订单: dynamic): Result {
    // ...
}

// 锁定步骤
@lock
step validate(data: dynamic) → validated {
    // ...
}

// 人类授权一次修改：加 @unlock
@lock
@unlock
fn 核心结算逻辑(订单: dynamic): Result {
    // 编译后 @unlock 自动删除，lock 文件哈希更新
}

// 可与其他标注组合
@lock
@version(a3f8c2)
@doc("核心计算逻辑")
fn calculateTotal(items: Array<dynamic>): float {
    // ...
}
```

## 语义

### lock 文件机制

编译时扫描所有 `@lock` 标注的符号，生成/对比 `witness.lock` 文件：

```json
{
  "locked": [
    { "symbol": "核心结算逻辑", "file": "orders.wit", "hash": "a3f8c2" },
    { "symbol": "特殊订单列表", "file": "orders.wit", "hash": "b7d9e1" }
  ]
}
```

三种状态：
- 符号**不在** lock 文件里 → 首次标记，插入，静默通过
- 符号**在** lock 文件里，哈希**一致** → 通过
- 符号**在** lock 文件里，哈希**变了** → **编译报错**

`witness.lock` 进 git。lock 文件的变更历史 = 所有被授权修改的历史。

### @unlock：一次性通行证

人类在 `@lock` 下方加 `@unlock`，表示授权本次修改：

1. 编译器看到 `@lock` + `@unlock` 同时存在
2. 允许哈希不一致（不报错）
3. 用新哈希更新 lock 文件
4. 从源文件删除 `@unlock` 标记
5. 下次编译：只有 `@lock`，哈希已是新值，正常通过

**@unlock 只能由人类添加。** AGENTS.md 明确规定 AI 不得添加 @unlock。

## 与其他功能的交互

**与 @observe：** @observe 可以自由出现在 @lock 代码里，只读观测不触发哈希变化（@observe 编译时被剥离，不计入哈希）。

**与 dynamic：** 把 @lock 代码内的 dynamic 固化为具体类型也会改变哈希，同样需要 @unlock 授权。

**与 @version：** @lock 和 @version 可同时标记同一个 fn。两者的哈希计算独立，@lock 管"能不能改"，@version 管"改了文档是否过时"。

## 已决定

**编译时哈希对比，不是运行时行为，不是 AI 自觉性**
- 理由：@lock 如果只是源码注释，AI 读不到就形同虚设。哈希对比是机械执行，不依赖 AI 看到注释。
- 放弃的方案：依赖 AI 读到 @lock 就停下来。AI 不一定先读文件再改文件，这个假设不可靠。

**@unlock 放源文件，不放单独配置文件**
- 理由：问题在哪里，解决在哪里。@unlock 出现在 git diff 里，和代码修改在同一个 commit 里，授权和修改的关联清晰可查。
- 放弃的方案：`.witness/unlock` 独立文件。引入了第二个文件，复杂度增加，没有对应的收益。

**@unlock 是一次性的，编译后自动删除**
- 理由：@unlock 是授权动作，不是持久状态。留在代码里等于永久解除锁定，违背 @lock 的语义。一次性用完即删，下次修改需要重新授权。

**@lock 可标记 const、fn、step，不能标记 feature**
- 理由：锁定 feature 等于锁定整个功能块，粒度太粗。需要锁定的是具体的执行逻辑单元。

## 使用原则

**@lock 只标记几乎不会改、改错了会出严重问题的东西。**

一个项目里被 @lock 的符号应该是少数：核心定价逻辑、监管要求写死的规则、特殊业务常量等。

如果你发现自己频繁给某个符号 @unlock，说明这个符号本来就不该被 lock——去掉它的 @lock。**频繁 unlock = 错误地使用了 @lock，不是需要简化 unlock 流程。**

lock 的摩擦感是设计的一部分：它在强迫你想清楚"这东西为什么要改"。

## 未决定

- 暂无
