# Actor 模型

## 是什么
需要持久状态的 feature 使用 Actor。Actor 是可选的——只有真的需要状态时才引入，不缺不补。每个 Actor 是独立的小世界，和外界只通过类型化消息通信。

## 语法

```witness
feature Orders {
    actor OrderProcessor {
        state {
            count: int = 0
            last: dynamic = null
        }

        step process(data: dynamic) → result {
            this.state.count++
            this.state.last = data
            send Logger.Log { count: this.state.count }
            result = compute(data)
        }
    }
}

// 发送消息：send 目标Actor.消息类型 { 字段 }
send Logger.Log { count: 5 }
send OrderProcessor.Process { data: incoming }
```

## 语义

- `state {}` 块：Actor 的持久状态，跨 step 调用保持
- step 内部的普通变量是临时的，随 step 结束消失
- `this.state.x`：访问持久状态
- `send Actor.Message {}`：向另一个 Actor 发送消息，异步
- Actor 之间不共享状态，只通过消息通信
- Actor 内部的 step 和普通 step 行为相同：自动记录执行时间，可以使用 @observe

## 与其他功能的交互

**与 feature：** Actor 嵌套在 feature 内部，是 feature 的可选状态容器。没有 Actor 的 feature 是无状态的。

**与 step：** Actor 内部的 step 遵循所有 step 的规则，包括步骤日志、@observe 支持。

**与 @observe：** Actor 的 state 字段可以被 @observe 观测。

## 已决定

**Actor 是可选的**
- 理由：传统 class 的问题是不管需不需要状态都得写 class，把组织、执行、状态、复用混在一个概念里。Witness 不缺不补——没有状态需求就不需要 Actor。

**消息是类型化的，不是字符串**
- 理由：字符串消息在编辑时无法验证——"Log" 还是 "log"？消息格式是什么？类型化消息让 AI 在编辑时就知道消息结构，不需要等到运行时才发现错误。
- 放弃的方案：字符串消息（类似 Erlang 的原子）。灵活但歧义多，AI 无法静态推断。

**state {} 块与临时变量分开**
- 理由：AI 需要一眼分辨"哪些是持久状态，哪些是临时变量"。混在一起需要 AI 自己推断，增加推断成本。显式的 state {} 块消除这个模糊。

**send 语法明确指定目标 Actor 和消息类型**
- 理由：`send Logger.Log {}` 比 `actor.send("Log", {})` 明确得多，AI 不需要追踪 actor 变量是什么类型。

## 未决定

- 见 OPEN.md Q-004：Actor 的生命周期（谁创建 Actor，什么时候销毁）
- 见 OPEN.md Q-005：消息队列满时的背压策略
