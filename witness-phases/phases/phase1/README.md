# Phase 1 — 解析 feature/step/fn 三层结构

## 目标
输入一段 Witness 源代码，输出结构化的语法树（AST）。
Witness 的程序结构是 feature > step > fn，解析器必须正确识别三层。

## 成功标准
输入：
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

输出包含 FeatureDecl、StepDecl、FnDecl 的 AST。

## 步骤
- [Step 1.1](./step1.md) — 初始化 Rust 项目
- [Step 1.2](./step2.md) — 定义语法规则（pest），支持中文、运算符优先级、成员访问
- [Step 1.3](./step3.md) — 构建 AST 数据结构
- [Step 1.4](./step4.md) — 解析器把代码变成 AST
- [Step 1.5](./test.md)  — 测试：你来验证

## 需要读的背景
- SPEC.md 第一章（第一原则 + 显式化原则）
- SPEC.md 第三章（三层结构）
- SPEC.md 第五章（类型系统）
- SPEC.md 第六章（函数）
