# Step 2.5 — 测试：Phase 2 验收

## 你来做的事

### 测试 1：基本执行和步骤日志
`examples/hello.wit`：
```witness
feature Orders {
    step load(source: string) → data {
        let x: int = 1
        let y: int = 2
        let z: int = x + y
    }
}
```
```bash
cargo run
```
预期：看到 `[Orders] step load → Xms`，终端和日志文件都有。

---

### 测试 2：多 step 执行时间
```witness
feature Orders {
    step step1(): void {
        let x: int = 1
    }
    step step2(): void {
        let y: int = 1000
    }
    step step3(): void {
        let z: int = 999
    }
}
```
预期：每个 step 都有时间记录，三个 step 的时间按顺序出现在日志里。

---

### 测试 3：fn 调用
```witness
feature Orders {
    step validate(data: dynamic) → validated {
        let ok: bool = checkSchema(data)
    }
}

fn checkSchema(data: dynamic): bool {
    return true
}
```
预期：step validate 执行时调用了 checkSchema fn，不报错。

---

### 测试 4：日志文件存在
```bash
cat witness.log
```
预期：有文本记录，格式是 `[feature] step name → Xms`。

---

### 测试 5：顶层 step（无 feature）
```witness
step load(): void {
    let x: int = 1
}

step save(): void {
    let y: int = 2
}
```
预期：日志中 feature 是 "top"，两条 step 记录。

---

## 判断标准
- 步骤日志有记录 ✓
- 每个步骤有执行时间 ✓
- fn 调用不报错 ✓
- 日志文件格式正确 ✓
- 顶层 step 可以省略 feature ✓

## 测试通过后
在 STATUS.md 记录测试结果，阶段改为 Phase 3。
进入 `phases/phase3/README.md`。

## 测试不通过
把报错信息告诉 Claude Code，继续修，不进入 Phase 3。