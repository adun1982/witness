# 三层结构：feature > step > fn

## 是什么
程序的执行结构天然分三层，Witness 把它显式化：
- `feature` — 组织单元，把相关的 step 放在一起，同时是执行图的声明
- `step` — 执行单元，结构上是 fn，但额外承担对运行时的执行事件义务
- `fn` — 复用单元，纯计算逻辑，对观测系统没有任何义务

这不是发明新概念，是把本来存在但被隐藏的东西显式化。

## step 和 fn 的本质区别

step 在结构上就是一个 fn：有输入、有输出、有函数体。区别在于 **step 强制触发一个执行事件**——运行时无条件记录：

| 字段 | 说明 |
|------|------|
| name | step 名称 |
| id | 执行实例 ID |
| 开始时间 | timestamp |
| 结束时间 | timestamp |
| 状态 | success / failed |
| 耗时 | ms |

fn 执行时什么都不记录。step 执行时以上字段必须被记录，这是 step 对运行时的承诺，不可省略，不可关闭。

这就是为什么 step 不是 fn，尽管结构相同。

## 两层观测分工

**第一层（全量，自动，零决策成本）**
每个 step 执行 → 运行时记录元数据 → 步骤日志

发现问题用这一层：哪个 step 慢了、失败了、没执行。

**第二层（按需，主动，有明确触发条件）**
第一层发现异常 → 怀疑某个 step 有问题 → 加 `@observe` → 看具体值

第一层告诉你"哪里有问题"，第二层告诉你"具体是什么值"。见 [observe.md](observe.md)。

## 语法

```witness
// feature 声明执行图：step 序列 + 数据流
feature Orders {
    step load(source: string) → data
    step validate(data) → validated        // data 来自 load 的输出
    step calculate(validated) → result    // validated 来自 validate 的输出
    step save(result)
}

// step 体：给声明的输出名赋值
step load(source: string) → data {
    data = readFile(source)
}

step validate(data: dynamic) → validated {
    validated = checkSchema(data) && checkRules(data)
}

// fn：纯计算，无执行事件
fn checkSchema(data: dynamic): bool {
    return includes(keys(data), "id")
}

// 小项目省略 feature，直接写 step 序列
step load("data.json") → data
step transform(data) → result
step save(result)
```

## 数据流机制

feature 声明就是执行图。`→ name` 语法声明输出绑定，该名称自动成为后续 step 可用的输入。

规则：
- step 的输入必须是 feature 级别的外部参数，或前序 step 的输出名
- step 体内必须给声明的输出名赋值
- 运行时按声明顺序执行，自动穿线数据

多输出：
```witness
step 查询(条件) → {单据列表, 明细列表} {
    单据列表 = query(条件, '单据')
    明细列表 = query(条件, '明细')
}
```

## 并行执行

运行时分析 feature 声明的依赖图，自动并行执行无依赖关系的 step，不需要额外语法。

```witness
feature Orders {
    step 查询单据(条件) → 单据列表
    step 查询明细(条件) → 明细列表    // 输入只依赖条件，和查询单据无关
    step 查询秘钥(条件) → 秘钥列表    // 同上
    step 分组聚合(单据列表, 明细列表, 秘钥列表) → 结果  // 依赖前三步
}
```

运行时判断：前三个 step 输入相互独立 → 自动并行。`分组聚合` 依赖三个输出 → 等全部完成再执行。

步骤日志时间戳自然反映并行：

```
[Orders] step 查询单据 → 0.8ms
[Orders] step 查询明细 → 1.2ms
[Orders] step 查询秘钥 → 0.5ms
[Orders] step 分组聚合 → 0.3ms  ← 等前三步完成后执行
```

开发者写顺序逻辑，运行时执行最优调度。

## 与其他功能的交互

- step 内部可加 `@observe` 深挖值，见 [observe.md](observe.md)
- 需要持久状态的 feature 使用 Actor，见 [actor.md](actor.md)
- step 执行事件的完整记录机制，见 [runtime.md](runtime.md)

## 已决定

**step = fn 的结构 + 执行事件义务**
- 决定：step 在结构上是 fn，但强制触发执行事件记录（name/id/时间/状态/耗时）
- 理由：这是 step 和 fn 的本质区别，也是 step 可观测的根本来源。fn 是纯计算，对观测系统透明；step 是业务执行单元，必须留下痕迹。

**feature 声明是执行图，数据流通过 → name 绑定显式声明**
- 决定：feature 块声明 step 序列和数据流，`→ name` 是输出绑定，后续 step 直接引用
- 理由：数据流显式在 feature 声明里，AI 读 feature 就能看到整个执行路径，不需要追踪函数调用链。

**并行执行由运行时自动推导，不需要新语法**
- 决定：运行时分析 feature 声明的依赖图，无依赖的 step 自动并行
- 理由：开发者不需要思考并发，只声明数据依赖。并行是执行优化，不是设计概念。不引入新语法，不破坏 step 不嵌套的原则。
- 放弃的方案：显式并行语法（parallel 块、parallel step 标注）。引入了新概念，而且"并行是 step 的一种嵌套"这条路会破坏 step 不嵌套的设计原则。

**fn 内部不可有 step**
- 决定：fn 内部不允许出现 step
- 理由：step 的语义是"独立的可观测的业务步骤"。fn 内的 step 变成了实现细节，无法独立观测。AI 的定位路径是 步骤日志 → 异常 step → step 内的 fn → @observe，这条路径要求 step 只存在于 feature 内部。

**feature 可选**
- 决定：小项目可以省略 feature，直接写 step 序列
- 理由：强制所有程序都有 feature 是过度约束。

**feature 不可嵌套，feature 无状态**
- 决定：feature 内部不能再有 feature；feature 不持有状态，状态归 Actor 管
- 理由：嵌套引入层级歧义；职责分离，feature 只做组织。

## 未决定

- 暂无
