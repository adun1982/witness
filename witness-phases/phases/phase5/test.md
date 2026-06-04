# Step 5.4 — 测试：Phase 5 验收

## 你来做的事

### 测试 1：Actor 注册和消息发送
```witness
feature Orders {
    actor Counter {
        state {
            count: int = 0
        }
        step increment(amount: int): void {
            this.state.count = this.state.count + amount
        }
    }
}
```
```bash
cargo run send Counter increment amount=5
```
预期：Actor 注册成功，step increment 执行，日志有记录。

---

### 测试 2：Actor 消息转发
```witness
feature Orders {
    actor Counter {
        state {
            count: int = 0
        }
        step increment(amount: int): void {
            this.state.count = this.state.count + amount
            send Logger.log { value: this.state.count }
        }
    }

    actor Logger {
        step log(value: int): void {
            let msg: int = value
        }
    }
}
```
```bash
cargo run send Counter increment amount=5
```
预期：
- Counter.increment 执行
- Counter 发送消息给 Logger
- Logger.log 执行
- 日志有两条记录：Counter.increment 和 Logger.log

---

### 测试 3：连续消息状态累积
```bash
cargo run send Counter increment amount=5
cargo run send Counter increment amount=3
```
预期：每次运行都是独立实例，count 不会跨运行累积。（第一版先这样，后续支持持久化状态）

如果需要测试同一运行内的连续消息：
```bash
cargo run send Counter increment amount=5 send Counter increment amount=3
```
预期：count 最终是 8，actor_states 有两条变化记录。

---

### 测试 4：Actor step 在日志中
```bash
cat witness_actor.log
```
预期：格式和普通 step 一样 `[ActorName] step name → Xms`。

---

### 测试 5：Actor + @observe
```witness
actor Counter {
    state {
        count: int = 0
    }
    step increment(amount: int): void {
        @observe("counter_state", this.state.count)
        this.state.count = this.state.count + amount
    }
}
```
预期：@observe JSON 文件记录 count 的值。

---

## 判断标准
- Actor 注册成功 ✓
- 消息发送和执行 ✓
- 消息转发（send → 另一个 Actor） ✓
- Actor step 记录到日志 ✓
- Actor + @observe 可以配合 ✓

## 测试通过后
在 STATUS.md 记录测试结果，阶段改为 Phase 6。
进入 `phases/phase6/README.md`。

## 测试不通过
把报错信息告诉 Claude Code，继续修，不进入 Phase 6。