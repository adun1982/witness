# Phase 2 — 执行 step 序列，记录步骤+执行时间

## 前提
Phase 1 测试通过。AST 解析正常，feature/step/fn 三层正确识别。

## 目标
能执行一个简单的 Witness 程序，每个 step 的执行时间写入文本流日志。
不记录值，只记录步骤和时间。开销极小。

## 成功标准
运行：
```witness
feature Orders {
    step load(source: string) → data {
        data = "hello"
    }
    step validate(data: dynamic) → validated {
        validated = checkSchema(data)
    }
}

fn checkSchema(data: dynamic): bool {
    return true
}
```

执行后日志输出：
```
[Orders] step load → 0.001ms
[Orders] step validate → 0.002ms
```

## 步骤
- [Step 2.1](./step1.md) — 统一 Runtime：eval + exec
- [Step 2.2](./step2.md) — 步骤日志：文本流
- [Step 2.3](./step3.md) — 执行 step 序列，记录时间
- [Step 2.4](./step4.md) — 集成到 main.rs
- [Step 2.5](./test.md)  — 测试：你来验证

## 需要读的背景
- SPEC.md 第四章（运行时架构：分层观测）
- SPEC.md 第三章（三层结构：step 是执行单元）
- phases/phase1/ 所有文件（已完成的解析器）
