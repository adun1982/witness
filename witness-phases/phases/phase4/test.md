# Step 4.3 — 测试：Phase 4 验收

## 你来做的事

### 测试 1：dynamic 变量的 @observe
```witness
step test(): void {
    let data: dynamic = "hello"
    @observe("dyn1", data)
}
```
```bash
cargo run
cat dyn1.json
```
预期：
```json
{
  "tag": "dyn1",
  "value": "hello",
  "declared_type": "dynamic",
  "actual_type": "string",
  "timestamp": ...
}
```
AI 看到 `declared_type: dynamic, actual_type: string` → 可以提议改成 `let data: string`。

---

### 测试 2：int 变量的 @observe
```witness
step test(): void {
    let x: int = 42
    @observe("int1", x)
}
```
预期：
```json
{
  "declared_type": "int",
  "actual_type": "int"
}
```
`declared_type == actual_type` → 不需要改动。

---

### 测试 3：dynamic 参与运算
```witness
step test(): void {
    let a: dynamic = 10
    let b: int = 5
    let c = a + b
    @observe("calc", c)
}
```
预期：c 的值是 15，不报错。dynamic 自动拆包参与运算。

---

### 测试 4：dynamic 多次运行不同类型
```witness
step test(): void {
    let data: dynamic = apiResponse()
    @observe("api", data)
}
```
第一次运行 data 是 string，第二次是 int。
预期：两次 JSON 的 actual_type 不同。AI 判断不能固化，保持 dynamic。

---

### 测试 5：dynamic 和 @lock 的交互
```witness
@lock
step 核心计算(data: dynamic): void {
    @observe("lock_dyn", data)
}
```
预期：@observe 正常工作，@lock 标记也被记录。AI 发现 actual_type 是 string，想改成 `string`，但因为有 @lock，不能直接改，要走协商。

---

## 判断标准
- dynamic 变量的 JSON 同时有 declared_type 和 actual_type ✓
- int 变量的 declared_type == actual_type ✓
- dynamic 自动拆包参与运算 ✓
- 不同运行中 actual_type 可以不同 ✓
- dynamic 和 @lock 可以共存 ✓

## 测试通过后
在 STATUS.md 记录测试结果，阶段改为 Phase 5。
进入 `phases/phase5/README.md`。

## 测试不通过
把报错信息告诉 Claude Code，继续修，不进入 Phase 5。
