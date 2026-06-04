# Step 6.3 — 测试：Phase 6 验收

## 你来做的事

### 测试 1：@lock 检查
```witness
@lock
fn 核心结算(x: int): int {
    return x
}

fn normal(x: int): int {
    return x + 1
}
```
```bash
witness check --lock-violations
```
预期：输出 `核心结算 被 @lock 保护`，normal 不出现。

---

### 测试 2：@lock 违规检测
1. 第一次运行 `witness check --lock-violations`，保存锁定哈希
2. 修改 `核心结算` 的函数体
3. 再次运行 `witness check --lock-violations`
4. 预期：报告 `[LOCK VIOLATION] fn 核心结算 已被修改！`

---

### 测试 3：@version 哈希一致
```witness
@version(a3f8c2)
@doc("把两个整数相加")
fn add(a: int, b: int): int {
    return a + b
}
```
先运行一次，记下实际哈希，把 @version 改成实际哈希再运行：
```bash
witness check --version-mismatch
```
预期：`[DOC] add：文档版本一致 ✓`

---

### 测试 4：@version 哈希不一致
修改函数 body（改变任何内容），不改 @version：
```bash
witness check --version-mismatch
```
预期：`[DOC] add：文档已过时！`

---

### 测试 5：有文档无版本
```witness
@doc("这个函数做了某件事")
fn process(x: int): int {
    return x
}
```
预期：`[DOC] process：有文档但无版本记录，建议加 @version(xxxxxx)`

---

### 测试 6：@lock + @version 组合
```witness
@lock
@version(a3f8c2)
@doc("核心结算，不能随便改")
fn 核心结算(x: int): int {
    return x
}
```
```bash
witness check --lock-violations --version-mismatch
```
预期：同时触发 LOCK 提示和 DOC 检查。

---

### 测试 7：git hook
```bash
cp scripts/pre-commit-hook.sh .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```
修改一个 @lock 函数后 git commit，预期被阻止。

---

## 判断标准
- @lock 标记的项被正确识别 ✓
- @lock 违规被检测到 ✓
- @version 哈希一致时显示 ✓ ✓
- @version 哈希不一致时显示过时警告 ✓
- 有文档无版本时给出建议 ✓
- @lock 和 @version 可以组合 ✓
- git hook 可以阻止 @lock 违规的提交 ✓

## 测试通过后
🎉 Phase 6 完成，Witness v0.3 核心功能全部实现。

在 STATUS.md 记录：
```markdown
## 状态
- **阶段**：完成
- **整体进度**：6 / 6 阶段
- **完成日期**：[日期]
```

## 下一步
回到主干讨论，决定第二版的方向。

## 测试不通过
把报错信息告诉 Claude Code，继续修。
