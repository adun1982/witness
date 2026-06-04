# Step 3.4 — 测试：Phase 3 验收

## 你来做的事

### 测试 1：@observe 生成 JSON
```witness
feature Orders {
    step test(): void {
        let x: int = 42
        @observe("test1", x)
    }
}
```
```bash
cargo run
cat test1.json
```
预期：JSON 内容包含 `"value": 42`，`"actual_type": "int"`。

---

### 测试 2：多个 @observe
```witness
step multi(): void {
    let a: int = 1
    let b: int = 2
    @observe("obs_a", a)
    @observe("obs_b", b)
}
```
```bash
cargo run
cat obs_a.json
cat obs_b.json
```
预期：两个 JSON 文件，分别记录 a 和 b 的值。

---

### 测试 3：@observe 在 fn 内部
```witness
step run(): void {
    let result = compute(10)
}

fn compute(n: int): int {
    @observe("fn_obs", n)
    return n * 2
}
```
```bash
cargo run
cat fn_obs.json
```
预期：JSON 内容包含 `"value": 10`。@observe 可以在 fn 内部使用。

---

### 测试 4：release 模式剥离
```bash
cargo run -- --release
ls *.json
```
预期：没有新的 JSON 文件生成。

---

### 测试 5：@observe 临时性验证
1. 运行程序，生成 test1.json
2. 删掉 @observe 行
3. 再次运行
4. 之前的 JSON 还在，但没有新的生成
5. 手动删掉 JSON 文件

这验证了 @observe 的"用完即删"工作流。

---

## 判断标准
- @observe 生成 JSON 文件 ✓
- JSON 包含 value、declared_type、actual_type、timestamp ✓
- 多个 @observe 各自生成文件 ✓
- fn 内部可以使用 @observe ✓
- release 模式剥离 @observe ✓
- @observe 用完可以手动删除 ✓

## 测试通过后
在 STATUS.md 记录测试结果，阶段改为 Phase 4。
进入 `phases/phase4/README.md`。

## 测试不通过
把报错信息告诉 Claude Code，继续修，不进入 Phase 4。
