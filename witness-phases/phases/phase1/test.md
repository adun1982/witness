# Step 1.5 — 测试：Phase 1 验收

## 你来做的事

### 测试 1：feature/step/fn 三层解析
在 `examples/hello.wit` 写入：
```witness
feature Orders {
    step validate(data: dynamic) → validated {
        validated = checkSchema(data)
    }
    step save(validated): void
}

fn checkSchema(data: dynamic): bool {
    return true
}
```
运行：
```bash
cargo run
```
预期：输出 JSON 格式的 AST，能看到 FeatureDecl 包含 StepDecl，顶层有 FnDecl。

---

### 测试 2：中文标识符
```witness
feature 订单处理 {
    step 校验(数据: dynamic) → 结果 {
        结果 = 检查格式(数据)
    }
}

fn 检查格式(数据: dynamic): bool {
    return true
}
```
预期：中文函数名、参数名、feature 名正确解析，不报错。

---

### 测试 3：运算符优先级
```witness
fn calc(a: int, b: int, c: int): int {
    return a + b * c
}
```
预期：AST 中 `b * c` 是一个 BinaryOp，`a + (b * c)` 是外层 BinaryOp。不是 `(a + b) * c`。

---

### 测试 4：成员访问
```witness
fn test(): int {
    let x = this.state.count
    return x
}
```
预期：`this.state.count` 解析为嵌套的 MemberAccess，不是三个独立 identifier。

---

### 测试 5：@observe 和 @lock
```witness
feature Orders {
    @lock
    step 核心结算(订单: dynamic) → 结果 {
        @observe("a1b2c3", 订单)
        结果 = 计算(订单)
    }
}
```
预期：step 的 annotations 里有 lock 和 observe，observe 的 value 是 "a1b2c3"。

---

### 测试 6：顶层 step（无 feature）
```witness
step load("data.json") → data
step transform(data) → result
step save(result)
```
预期：Program 的 steps 字段有三个 StepDecl，features 为空。

---

## 判断标准
- feature/step/fn 三层正确解析 ✓
- 中文标识符不报错 ✓
- 运算符优先级正确（`a + b * c` = `a + (b * c)`）✓
- 成员访问解析为嵌套结构 ✓
- @observe 和 @lock 被正确识别 ✓
- 顶层 step 可以省略 feature ✓

## 测试通过后
在 STATUS.md 记录测试结果，阶段改为 Phase 2。
进入 `phases/phase2/README.md`。

## 测试不通过
把报错信息告诉 Claude Code，继续修，不进入 Phase 2。
