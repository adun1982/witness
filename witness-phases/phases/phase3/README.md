# Phase 3 — @observe：AI 的 console.log

## 前提
Phase 2 测试通过。步骤日志正常记录。

## 目标
实现 @observe 标记。AI 在代码中插入 @observe("tag", expr)，运行后生成 tag.json。
调试完删掉 @observe 行和 JSON 文件。

## 成功标准
```witness
feature Orders {
    step validate(data: dynamic) → validated {
        @observe("a1b2c3", data)
        validated = checkSchema(data)
    }
}
```

运行后生成 `a1b2c3.json`：
```json
{
  "tag": "a1b2c3",
  "value": null,
  "declared_type": "dynamic",
  "actual_type": "null",
  "timestamp": 1717483621000
}
```

## 步骤
- [Step 3.1](./step1.md) — @observe 语法解析和 AST
- [Step 3.2](./step2.md) — 运行时生成 JSON 文件
- [Step 3.3](./step3.md) — 编译时剥离 @observe（release 模式）
- [Step 3.4](./test.md)  — 测试：你来验证

## 需要读的背景
- SPEC.md 第七章（@observe：AI 的 console.log）
- SPEC.md 第五章（dynamic：占位符，@observe 记录 actual_type）
