# @observe

## 是什么
AI 的 `console.log`。人类调试用 console.log，AI 没有这个能力。@observe 是 AI 插入的临时观测标记，运行后生成 JSON 文件，AI 读取后删掉。

## 语法

```witness
step validate(data: dynamic) → validated {
    @observe("45454AX", data)     // ID 是随机短字符串，AI 自己生成
    validated = checkSchema(data)
}

// 也可以出现在 fn 内部
fn checkSchema(data: dynamic): bool {
    @observe("b2c3d4", data)
    return includes(keys(data), "id")
}
```

运行后在当前目录生成 `45454AX.json`：
```json
{
  "value": { "id": "001", "amount": 100 },
  "declared_type": "dynamic",
  "actual_type": "object",
  "timestamp": 1717483621000
}
```

## 语义

- 运行时在当前工作目录生成 `[id].json`
- 即时写入，不缓冲，保证 AI 调试时数据不丢
- 发布构建（release build）编译时自动剥离所有 @observe，不进入生产代码
- 调试完毕：AI 删除代码里的 @observe 行 + 对应的 JSON 文件

**dynamic 变量的特殊行为：**
当观测的变量声明类型是 dynamic 时，JSON 额外输出 `actual_type` 字段，见 [dynamic.md](dynamic.md)。

## 与其他功能的交互

**与 @lock：** @observe 可以出现在 @lock 标记的代码里，因为它是只读观测，不修改逻辑，不触发协商流程。

**与 dynamic：** 观测 dynamic 变量时强制输出 declared_type + actual_type，见 [dynamic.md](dynamic.md)。

**与 runtime：** @observe JSON 是即时写入，与步骤日志的批量写入策略不同，见 [runtime.md](runtime.md)。

## 已决定

**ID 由 AI 生成，格式为随机短字符串**
- 理由：ID 的唯一作用是把代码里的标记和 JSON 文件对应起来。不需要有意义的命名，随机短字符串（6-8位）足够，冲突概率极低。

**存为 JSON 文件，不用数据库**
- 理由：零依赖。AI 读文件是内置能力。引入数据库等于引入外部故障点。
- 放弃的方案：SQLite。多一个依赖，多一个可能出问题的地方，对调试场景毫无增益。

**发布构建编译时剥离**
- 理由：@observe 是调试工具，生产代码里有 @observe 是错误状态。让编译器保证它不发生，不依赖开发者记得删。

**可出现在 step 和 fn 内部**
- 理由：AI 需要在任何位置观测值。限制只在 step 里用会让 fn 内部的问题无法定位。

**临时性：用完即删**
- 理由：长期留在代码里的 @observe 是噪音。设计上强调临时性，让 AI 知道"用完要删"是规范操作，不是可选项。

## 未决定

- 暂无
