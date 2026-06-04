# CONTEXT.md — 会话入口

## 当前状态
核心设计讨论阶段。@lock 和三层结构已完善，数据流和并行机制已决定。

## 上次会话
- 深入讨论 @lock：lock 文件哈希机制 + @unlock 一次性授权，关闭 Q-003
- 讨论 step vs fn 的本质区别：step = fn 结构 + 执行事件义务
- 确定数据流机制：feature 声明是执行图，→ name 绑定，运行时穿线
- 确定并行方案：运行时自动依赖推导，无需新语法
- 明确两层观测分工：步骤日志（发现问题）vs @observe（诊断问题）
- 更新 three-layers.md 和 runtime.md

## 下一步
继续讨论其他未决功能，或开始处理基础语法问题。
- Q-001 控制流（最优先，基础语法缺失）
- Q-002 错误处理

## 需要阅读
- 核心结构 → features/three-layers.md
- 观测机制 → features/runtime.md + features/observe.md
- 未决问题 → OPEN.md
