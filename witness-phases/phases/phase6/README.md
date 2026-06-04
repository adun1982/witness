# Phase 6 — @lock 工具链 + @version 哈希对比

## 前提
Phase 5 测试通过。Actor 正常工作。

## 目标
1. @lock 不只是 AST 里的标记，而是通过工具链拦截 AI 对锁定区域的修改
2. @version 编译时生成 fn 内容哈希，AI 对比发现文档是否过时

## 成功标准
```bash
witness check --lock-violations
```
输出哪些 @lock 区域被修改了。

```bash
witness check --version-mismatch
```
输出哪些 @version 与当前函数内容哈希不匹配。

## 步骤
- [Step 6.1](./step1.md) — @lock 工具链：CLI check 命令
- [Step 6.2](./step2.md) — @version 哈希生成和对比
- [Step 6.3](./test.md)  — 测试：你来验证

## 需要读的背景
- SPEC.md 第七章（@lock、@version、@doc）
