# Witness Language — 顶层设计

> 为 AI 时代设计的语言 — 人写起来像 TS，AI 用起来有眼睛。

---

## 第一原则：可观测性

Witness 的设计标准只有一个：**这段代码的执行过程可以被完整观测吗？**

所有现有语言假设代码的读者和写者是人类，AI 是后来硬塞进去的。Witness 反过来——AI 是第一公民，人类是轻量使用方。消除歧义优先，人类体验其次。

---

## 显式化原则

程序结构本来就分三层，只是被隐藏了。Witness 把它显式化：

- `step`：执行顺序，一直都在，只是藏在 fn 里
- `feature`：逻辑分组，一直都在，只是藏在开发者脑子里
- `fn`：复用逻辑，传统语言已经显式了

显式化之后，AI 不用推理——代码结构就是程序结构，所见即所是。

---

## 设计哲学

**每件事只有一种写法。** 同一件事存在多种写法等于制造歧义，歧义是 AI 生成错误代码的根本原因。

**决定即规则。** 语言设计没有正确答案，只有决定。争论正确答案是浪费时间，做决定是唯一出路。

**渐进式 AI 效率。** 不是渐进式类型安全（TS 的方向）。类型标注是性能优化，不是强制规则。越清晰，AI 推理成本越低，但不标注也合法。

**职责分离优于概念复用。**

| 职责 | 传统语言 | Witness |
|------|----------|---------|
| 组织 | fn / class | feature |
| 执行 | fn / class | step |
| 复用 | fn | fn |
| 状态 | class | Actor（可选） |

不缺不补，缺什么补什么。

---

## 功能索引

| 功能 | 一句话描述 | 详情 |
|------|-----------|------|
| 三层结构 | feature 组织，step 执行，fn 复用；fn 内不可有 step | [features/three-layers.md](features/three-layers.md) |
| fn | 复用单元，被 step 调用，内部只有计算逻辑 | [features/fn.md](features/fn.md) |
| 类型系统 | 渐进式精确，越清晰 AI 效率越高 | [features/types.md](features/types.md) |
| dynamic | 占位符类型，AI 观测后可固化为具体类型 | [features/dynamic.md](features/dynamic.md) |
| @observe | AI 的 console.log，生成 JSON 文件，用完即删 | [features/observe.md](features/observe.md) |
| @lock | AI 修改前必须协商，工具链拦截，不是运行时行为 | [features/lock.md](features/lock.md) |
| @version + @doc | 编译时内容哈希，自动发现文档过时 | [features/version.md](features/version.md) |
| Actor | 可选状态容器，类型化消息通信，不缺不补 | [features/actor.md](features/actor.md) |
| 运行时 | Rust 实现，步骤日志 + 分层观测，零外部依赖 | [features/runtime.md](features/runtime.md) |

---

## 未决定的问题

见 [OPEN.md](OPEN.md)。当前最需要讨论：

- **Q-001** 控制流语法（if/else/loop 完全未定义）
- **Q-002** 错误处理（Result 使用约定未定义）
- **Q-008** 模块系统（多文件支持未定义）
