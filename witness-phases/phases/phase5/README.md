# Phase 5 — Actor：状态管理，真消息队列

## 前提
Phase 4 测试通过。dynamic 和 @observe 正常工作。

## 目标
实现 Actor 模型。Actor 在 feature 内部，提供状态归属。
消息队列是真异步的（单线程轮询，不是递归调用）。
Actor 的 step 也记录执行时间。

## 成功标准
运行：
```witness
feature Orders {
    actor Counter {
        state {
            count: int = 0
        }

        step increment(amount: int) → result {
            this.state.count = this.state.count + amount
            result = this.state.count
            send Logger.Log { value: this.state.count }
        }
    }

    actor Logger {
        step log(value: int): void {
            let msg: int = value
        }
    }
}
```

手动触发消息后，步骤日志中有两条记录：
```
[Orders.Counter] step increment → Xms
[Orders.Logger] step log → Xms
```

## 步骤
- [Step 5.1](./step1.md) — Actor 语法和 AST
- [Step 5.2](./step2.md) — Actor 运行时：状态 + 消息队列
- [Step 5.3](./step3.md) — Actor step 记录到步骤日志
- [Step 5.4](./test.md)  — 测试：你来验证

## 需要读的背景
- SPEC.md 第三章（三层结构：Actor 在 feature 内部）
- SPEC.md 第四章（运行时：Actor 模型，可选的状态管理）