# Phase 4 — dynamic：占位符，AI 观测后可补类型

## 前提
Phase 3 测试通过。@observe 可以生成 JSON。

## 目标
实现 dynamic 类型的完整支持：
1. dynamic 变量在运行时包装为 DynamicValue
2. @observe 的 JSON 中同时记录 declared_type 和 actual_type
3. AI 可以通过 @observe 发现 dynamic 变量的实际类型，决定是否固化

## 成功标准
```witness
step test(): void {
    let data: dynamic = "hello"
    @observe("dyn1", data)
}
```

运行后 `dyn1.json`：
```json
{
  "tag": "dyn1",
  "value": "hello",
  "declared_type": "dynamic",
  "actual_type": "string",
  "timestamp": 1717483621000
}
```

AI 看到 `declared_type = dynamic, actual_type = string` → 可以提议把 `let data: dynamic` 改成 `let data: string`。

## 步骤
- [Step 4.1](./step1.md) — DynamicValue 运行时实现
- [Step 4.2](./step2.md) — @observe JSON 记录 declared_type 和 actual_type
- [Step 4.3](./test.md)  — 测试：你来验证

## 需要读的背景
- SPEC.md 第五章（dynamic：占位符，不是 any）
- SPEC.md 第七章（@observe 与 dynamic 的配合）
