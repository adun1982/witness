# WITNESS Language Specification
> Version 0.4 — Working Draft
> 为AI时代设计的语言 — 人写起来像TS，AI用起来有眼睛。

---

## 一、第一原则

Witness 的顶层设计不是语法，不是效率，是**可观测性**。

所有现有语言的设计假设是：代码的读者和写者是人类。AI 是后来硬塞进去用这套工具的。Witness 反过来——AI 是第一公民，人类是轻量使用方。

- 语法设计的标准：这段代码的执行过程可以被完整观测吗
- 类型系统存在的理由：让每个值的状态在任意时刻都是明确可查的
- AI 的角色：可观测系统的第一消费者
- 消除歧义优先，人类体验其次

### 1.1 显式化原则

程序天然就是按 step 执行的，代码天然就是按 feature 分组的。传统语言从来没有把它们显式化——step 藏在 fn 里面，feature 藏在开发者的脑子里。

Witness 不是在发明新概念。是在把**本来就存在但被隐藏的东西**显式化。

- step：执行顺序，一直都在，只是藏在 fn 里
- feature：逻辑分组，一直都在，只是藏在开发者脑子里
- fn：复用逻辑，这个传统语言已经显式了

显式化之后，AI 不用推理了——代码结构就是程序结构，所见即所是。

### 1.2 重复优于耦合

引用的真相：你引用的东西，未来改了，你不知道。你改了，引用你的东西也不知道。所谓的复用，实际上是在两个地方之间埋了一根线，这根线没有任何机制保证不断。

DRY 原则骗了所有人。消灭重复的代价是制造耦合。耦合比重复更危险，因为重复你能看见，耦合你看不见。

Witness 的立场：宁可重复，不可耦合。唯一允许耦合的地方是 fn，因为 fn 是最底层，没有子结构，耦合范围可控。

---

## 二、设计哲学

### 2.1 每件事只有一种写法
规则足够少但足够严格。同一件事存在多种写法等于制造歧义，歧义是 AI 生成错误代码的根本原因。

例外：渐进式精确允许类型标注有无两种状态，这是有意的权衡，不是规则的松动。标注和不标注是同一个写法的不同精确度，不是两种写法。

### 2.2 决定即规则
语言中的每一个规定不是因为某种写法天然正确，而是因为有人做了决定。争论是在寻找正确答案，但设计没有正确答案，只有决定。

### 2.3 渐进式精确（Progressive Precision）
不强制所有人达到同一个精确度，精确度和收益成正比，人类自己选择投入多少。

- **新手路径**：什么都不标注，dynamic 随便用，能跑就行，运行时兜底
- **老鸟路径**：全部标注清晰，AI 推理成本最低，执行效率最高

这不是渐进式类型（TS 的方向）。TS 是渐进式安全，Witness 是**渐进式 AI 效率**。

### 2.4 所有人都在想错方向
AI 崛起后整个行业的思路：AI 犯错 → AI 不够聪明 → 更大的模型 / 更好的 prompt / 更多工具。

没有人倒过来想：AI 犯错 → AI 看不到发生了什么 → 让发生的事可以被看到。

所有人都在想办法让 AI 更聪明，没有人在想办法让世界对 AI 更透明。Witness 是第一个选择后者的语言。

### 2.5 职责分离优于概念复用
传统语言用 fn 一个概念承担组织、执行、复用三个职责。class 用一个概念承担状态、组织、执行、复用、封装、继承六个职责。概念承担的职责越多，AI 越看不清。

Witness 的方法：每个概念只做一件事。

| 职责 | 传统语言 | Witness |
|------|----------|---------|
| 组织 | fn / class | feature |
| 执行 | fn / class | step |
| 复用 | fn | fn |
| 状态 | class | Actor（可选） |

不缺不补，缺什么补什么。

---

## 三、三层结构：功能 > 步骤 > 函数

### 3.1 概念定义

```
feature（功能）= 纯分组，不可嵌套，不可引用
step（步骤）   = 自包含的执行单元：接口（input/output）+ 实现（fn:）
fn（函数）     = 唯一可复用单元，fn 可以调 fn
```

### 3.2 依赖规则

```
feature — 零耦合，不引用其他 feature
step    — 零耦合，step 之间不引用，数据靠类型链流动
fn      — 唯一允许耦合的地方，fn 可以调 fn
```

三条硬规则：
1. **step 不调 step** — step 之间只通过 input/output 的类型链传递数据
2. **feature 不引 feature** — feature 是扁平目录，不是树
3. **fn 可以调 fn** — 唯一的耦合入口，关在最小的笼子里

### 3.3 step 的结构

step 是自包含的规范块。看一个 step 就知道完整逻辑，不用去别处找实现。

```witness
feature OrderCreation {

    // 公共 fn：跨 step 可复用
    fn checkFields(data): bool {
        return hasKey(data, "id")
    }

    fn applyDiscount(amount: float): float {
        return amount > 1000 ? 0.1 : 0.0
    }

    // step：接口 + 实现，自包含
    step Validate {
        input: RawOrderData
        output: ValidatedOrder
        fn: {
            let fields = checkFields(input)
            let rules = input.amount > 0
            return merge(fields, rules)
        }
    }

    step CalculatePrice {
        input: ValidatedOrder
        output: PricedOrder
        fn: {
            let discount = applyDiscount(input.amount)
            let total = input.price - discount
            return { ...input, total: total }
        }
    }

    step Save {
        input: PricedOrder
        output: SavedOrder
        fn: {
            return db.insert(input)
        }
    }

    step Notify {
        input: SavedOrder
        output: void
        fn: {
            send Email.Send { to: input.email, body: "done" }
        }
    }
}
```

### 3.4 数据流靠类型链，不靠变量名

step 之间的连接由类型系统保证，不由命名约定保证：

```
Validate      → ValidatedOrder  → CalculatePrice
CalculatePrice → PricedOrder     → Save
Save          → SavedOrder      → Notify
```

AI 不用猜"哪个变量的输出传给哪个 step"——input/output 的类型链就是执行链。看一眼就知道整个 feature 的流程。

对 AI 而言：类型匹配 = 数据流 = 执行顺序。不用推理。

### 3.5 input 的绑定规则

step 的 fn: 块内，`input` 是语言保留绑定，指向 step 声明的 input。

```witness
step Validate {
    input: RawOrderData       // 声明类型
    output: ValidatedOrder
    fn: {
        let fields = checkFields(input)   // input 就是 RawOrderData
    }
}
```

这不是隐式绑定，是语言规定。每个 fn: 块内都有 `input`，这是唯一写法。

### 3.6 fn: 块的限制

fn: 块是 step 的私有实现，有以下限制：
- 可以调用公共 fn
- 不可以调用其他 step
- 不可以有 step 声明

fn: 块本质上就是一个匿名函数体，它的输入是 `input`，它的输出是 `return` 值（对应 step 的 output 类型）。

### 3.7 公共 fn 与 step 内 fn: 的关系

```
feature 里的 fn = 公共 fn，可被任何 step 的 fn: 调用，可复用
step 里的 fn:  = 私有实现，属于这个 step，不可被其他 step 调用
```

公共 fn 之间可以互相调用。这是唯一允许耦合的地方。fn 调 fn 对 AI 不友好，但路不堵死——如果 fn 之间的调用链深了，人会觉得烦，会想拆成 step，step 的自包含性就把混乱重新消化了。

### 3.8 简单程序可以省略 feature

小项目不需要 feature 分组，直接写 step 序列：

```witness
step Load {
    input: string
    output: Data
    fn: {
        return readFile(input)
    }
}

step Transform {
    input: Data
    output: Result
    fn: {
        return process(input)
    }
}
```

feature 是按需的，不是强制的。程序大了自然需要分组，feature 就出现了。

### 3.9 为什么 step 之间不引用

引用制造耦合。耦合比重复更危险——重复你能看见，耦合你看不见。

两个 step 有相似的校验逻辑，解决方案：
1. 抽成公共 fn，两个 step 的 fn: 都调它
2. 如果不值得抽 fn，就重复写

不要为了消灭重复让 step 互相引用。step 之间的唯一关系是数据流，不是代码引用。

---

## 四、运行时架构

### 4.1 实现语言：Rust
- 低开销执行记录，Rust 可将开销压到极致
- 多线程是一等公民，无 GC 停顿
- Rust 的复杂度由运行时内部承担，语言使用者不感知

### 4.2 分层观测

全量记录所有值是不现实的——开销巨大，99% 的数据没人看。

Witness 的观测策略：**轻量全量 + 按需深挖**。

| 层级 | 记录什么 | 开销 | 用途 |
|------|----------|------|------|
| 第一层：步骤日志 | 每个 step 的执行时间 | 极小 | 全量，发现问题 |
| 第二层：@observe | AI 标记的值 | 按需 | AI 深挖具体值 |

类比医生看病：
- 体检报告（步骤日志）：各项指标 → 发现异常项
- 专项检查（@observe）：针对异常项深入查 → 确诊问题

不是每次体检都做全套 CT + MRI。

### 4.3 步骤日志

运行时记录每个 step 的执行时间，格式极简：

```
[OrderCreation] step Validate → 0.3ms
[OrderCreation] step CalculatePrice → 1.2ms  ← 慢了，AI 注意到
[OrderCreation] step Save → 0.5ms
[OrderCreation] step Notify → 0.2ms
```

AI 看到哪个 step 慢了、哪个 step 没执行，就知道问题在哪。然后自己决定在哪里加 `@observe` 深挖。

日志只记录步骤和时间，不记录值。开销极小，可以全量记录。

### 4.4 @observe：AI 的 console.log

人类调试最简单的办法是 `console.log(x)`，随时加随时删。但 AI 不能 console.log。

`@observe` 就是 AI 的 console.log。

```witness
step CalculatePrice {
    input: ValidatedOrder
    output: PricedOrder
    fn: {
        @observe("45454AX", input)
        let discount = applyDiscount(input.amount)
        let total = input.price - discount
        return { ...input, total: total }
    }
}
```

运行后生成 `45454AX.json`：

```json
{
  "value": { "id": "001", "amount": 100 },
  "declared_type": "ValidatedOrder",
  "actual_type": "object",
  "timestamp": 1717483621000
}
```

AI 读取 JSON，看到 input 的实际值和实际类型，调试完删掉 `@observe` 行和 JSON 文件。

**特性：**
- 临时性的：用完即删，不污染代码
- 按需的：AI 标记什么就记录什么
- 零依赖的：写 JSON 文件，不需要外部数据库
- 编译时剥离的：发布构建自动移除所有 @observe

### 4.5 日志写入策略

- 步骤日志：append-only 文本流，内存缓冲，批量写入，不阻塞执行
- 崩溃安全：缓冲区未写入的数据在下次启动时从文本流重建
- @observe JSON：即时写入，保证 AI 调试时数据不丢

### 4.6 多线程模型：Actor 模型

不是每个 feature 都需要状态。只有需要状态的 feature 才用 Actor。

每个 Actor 是一个独立的小世界，和外界只通过消息沟通。AI 本身就是一个 Actor，和运行时平等通信。

```witness
feature Orders {
    actor OrderProcessor {
        state {
            count: int = 0
            last: dynamic = null
        }

        step process {
            input: dynamic
            output: dynamic
            fn: {
                this.state.count++
                this.state.last = input
                send Logger.Log { count: this.state.count }
                return input
            }
        }
    }
}
```

状态是可选的，不是强制的。class 的问题是：不管需不需要状态，都得写 class。Witness 不缺不补。

---

## 五、类型系统

### 5.1 核心原则：渐进式精确
类型标注是性能优化，不是强制规则。越清晰，AI 推理成本越低。模糊是开发者自己的选择，代价透明。

### 5.2 基础类型

| 类型 | 说明 |
|------|------|
| `int` | 整数，与 float 严格区分，不允许隐式转换 |
| `float` | 浮点数 |
| `string` | 字符串，可变 |
| `bool` | 布尔值 |
| `null` | 唯一空值，无 undefined，必须显式声明才能为 null |
| `Array<T>` | 长度可变，支持泛型 |
| `dynamic` | 占位类型，见下节 |

### 5.3 dynamic 类型

dynamic 不是 any。any 是放弃类型，dynamic 是**占位符**。

```witness
let data: dynamic = apiCall()   // 我暂时不知道类型，先占着
```

dynamic 的生命周期：

```
第一天：let data: dynamic = apiCall()     // 开发者写的，类型未知

         ↓ 运行几次，AI 查 @observe 或步骤日志

第二天：let data: string = apiCall()      // AI 发现每次返回都是 string，补上了
```

dynamic 告诉 AI 两件事：
1. 这个类型没有明确定义
2. 你要自己观测

AI 观测后，可以把 dynamic 补成固定类型。补完之后，推理成本降低。

**观测记录中的 dynamic：**

当变量声明为 dynamic 时，@observe 的 JSON 会同时记录声明类型和实际类型：

```json
{
  "declared_type": "dynamic",
  "actual_type": "string",
  "value": "hello"
}
```

AI 看到这一行，逻辑就很清楚：
- `declared_type == actual_type` → 类型已明确，不用管
- `declared_type == dynamic, actual_type == string` → 可以固化，AI 提议改成 `string`
- `declared_type == dynamic, actual_type` 每次不一样 → 不能固化，保持 dynamic

dynamic 和 @lock 的交互：AI 提议把 dynamic 改成 string，但如果这个变量在 @lock 的 step/fn 里，AI 不能直接改，要走协商。

**dynamic 固化规则：**

dynamic 不是必须固化的。只有确定的东西才固化。不确定的保持 dynamic，没有中间态，不需要回退机制。

- 观测结果不稳定 → 不固化，保持 dynamic
- 观测结果稳定 → 提议固化
- 固化后发现错了 → 那就是观测不够，改回 dynamic，这不是回退，是重新判断

### 5.4 变量声明

```witness
let x = 1              // 可变变量，类型推断
let x: int = 1         // 可变变量，显式类型
const PI: float = 3.14 // 常量
```

### 5.5 泛型与枚举

```witness
// 泛型
fn first<T>(arr: Array<T>): T { ... }

// 枚举带数据
enum Result {
    Success(data),
    Error(message)
}
```

---

## 六、函数

### 6.1 两种 fn

```
公共 fn — feature 级别，可被任何 step 的 fn: 调用，可复用
fn:     — step 私有实现，不可被其他 step 调用
```

公共 fn 是 Witness 的唯一复用单元。fn: 是 step 的执行体，不是复用单元。

### 6.2 公共 fn 语法

```witness
fn add(a: int, b: int): int {
    return a + b
}

// 参数类型可省略
fn process(data): void {
    // ...
}

// 无返回值，void 可省略
fn log(msg: string) {
    // ...
}
```

### 6.3 设计决定

| 项目 | 决定 |
|------|------|
| 关键字 | `fn`，不是 `function`。少一个字符乘以几万次是真实收益，对 AI 上下文长度是真实成本。 |
| 参数类型 | 可选。标注减少运行时推断，不标注运行时记录实际类型。 |
| 返回类型 | 可选。不标注运行时观察实际返回值。 |
| `void` | 存在。明确声明无返回值，运行时零推断。不写也合法，运行时观察。 |
| 存在意义 | 公共 fn 是复用单元。fn: 是执行单元，不属于这里。 |
| 耦合规则 | fn 可以调 fn。这是唯一允许耦合的地方。 |

### 6.4 函数版本与文档一致性
编译时给每个函数生成内容哈希。文档绑定这个哈希。函数内容变了，哈希变了，AI 一眼发现文档已过时。不需要人类手动维护版本号。

```witness
@version(a3f8c2)
@doc("处理特殊折扣订单")
@lock
fn 特殊订单处理(订单号: string): void {
    // 函数内容
}
```

---

## 七、标注系统（@ 系列）

@ 是 Witness 的协作协议标注系统，定义人类和 AI 的协作边界。

### 7.1 @observe — AI 的 console.log
AI 在任何位置插入观测标记，运行后生成对应的 JSON 文件。

```witness
step CalculatePrice {
    input: ValidatedOrder
    output: PricedOrder
    fn: {
        @observe("a1b2c3", input)          // AI 想看这个值
        let discount = applyDiscount(input.amount)
        let total = input.price - discount
        return { ...input, total: total }
    }
}
```

运行后生成 `a1b2c3.json`，AI 读取后删掉标记和文件。

**特性：**
- 临时性：调试完即删
- 可出现在任何位置：step 的 fn: 内部、公共 fn 内部
- 编译时剥离：发布构建自动移除
- 与 dynamic 配合：JSON 中同时记录 declared_type 和 actual_type

### 7.2 @lock — 改动必须协商
AI 看到 @lock 就知道：这里要停下，和人类商量怎么改，人类确认后才能动。

解决的真实问题：大项目里 AI 悄悄改了底层，没人知道，隐患埋下了。@lock 让改动不能悄悄发生。

```witness
@lock
const 特殊订单列表 = ['YY03001-260321-0041', 'YY13901-260326-0010']

@lock
fn 核心结算逻辑(订单: dynamic): Result {
    // ...
}
```

@lock 的执行方式：通过工具链拦截（CLI check 命令、git hook、LSP），不是运行时打印一行文字。

### 7.3 @version 和 @doc — 文档一致性
编译时自动生成函数内容哈希，@version 绑定哈希，AI 对比发现文档是否过时。

```witness
@version(a3f8c2)
@doc("把两个整数相加")
fn add(a: int, b: int): int {
    return a + b
}
```

### 7.4 扩展方向（未决定，留白）

```witness
@observe    // 已决定，AI 的临时观测标记
@lock       // 已决定，必须协商才能改
@version    // 已决定，函数版本哈希
@doc        // 已决定，文档绑定
@notify     // 改了要通知人类，不需要确认（未来）
@ai         // 人类不用管，AI 全权负责（未来）
@deprecated // 废弃提醒（未来）
```

@ 系列天然具备扩展性，用到了再加，不破坏任何已有设计。

---

## 八、AI 集成

### 8.1 AI 的理解策略

**传统语言（fn 是主体）：**
```
AI 读所有 fn → 跟踪调用链 → 推测执行顺序 → 基于推测继续写
```
上下文开销 O(n)，全程都是推测。

**Witness（feature > step, fn）：**
```
第一步：读 feature 列表 → 程序有哪几块（O(1)）
第二步：读每个 feature 的 step → 每块做什么（看 input/output 类型链）
第三步：看某个 step 的 fn: → 完整逻辑在这，不用跳转
第四步：需要的话看公共 fn → 按需深入
第五步：需要的话 @observe → 看具体值（按需）
```
上下文开销 O(log n)，从全量扫描变成按需深入。

### 8.2 AI 的调试策略

```
步骤日志 → 发现异常 step → 看这个 step 的 fn: → @observe 深挖
```

类比：
- 步骤日志 = 体检报告，发现异常指标
- @observe = 专项检查，确诊问题

### 8.3 AI 和 dynamic

AI 看到 dynamic，知道"这个类型没有明确定义，我要自己观测"。观测方式：
1. 看步骤日志里这个 step 的执行时间是否异常
2. 加 `@observe`，运行，看 JSON 里的 actual_type
3. 如果 actual_type 稳定，提议把 dynamic 补成固定类型
4. 如果 actual_type 不稳定，保持 dynamic，不固化

### 8.4 人机协作边界
@ 系列标注定义了人类和 AI 的协作边界，直接写在代码里，不靠口头约定，不靠注释。

- @observe：AI 临时观测，用完即删
- @lock：AI 必须协商才能改
- @version + @doc：AI 自动发现文档是否过时

---

## 九、与现有生态的关系

不直接调用 Rust 库或 npm 包。需要的实现拿来改造，不直接依赖。直接调用等于继承别人的历史债。

第一版没有包管理系统。等 Witness 真正有第二个人用时再设计。

**代价是显式的**：Witness 第一版写出的任何非平凡程序，都需要从零实现基础功能（HTTP 请求、JSON 解析、文件 I/O）。我们用生态隔离换来了无历史债，放弃了现成轮子。什么时候重新评估这个决定：当有了第二个用户，且这个用户因为不能调 HTTP 库而放弃使用时。

---

## 十、可变性分类

不可变的东西动了就不是 Witness。可变的东西由受众决定。

### 10.1 不可变（对 AI 有益）

| # | 决定 | 为什么不可变 |
|---|------|-------------|
| 1 | 可观测性第一原则 | 整个语言的存在前提 |
| 2 | 显式化原则 | step 和 feature 不是发明，是把已有的东西露出来。退回去隐式，就退成了普通语言 |
| 3 | feature/step/fn 三层分离 | AI 从 O(n) 降到 O(1) 的核心机制 |
| 4 | step 不调 step | 三层分离的牙齿。没有它，step 重新耦合，观测性退化 |
| 5 | feature 不引 feature | feature 是扁平目录，嵌套 = 耦合 |
| 6 | 轻量全量 + 按需深挖 | 可观测性的实现策略，两端都不能退 |
| 7 | @observe 临时性 | 如果变成永久标记，就从调试工具变成日志系统，职责混了 |
| 8 | dynamic 是占位符 | 如果变成 any，就失去了"AI 知道这里需要观测"的信号 |
| 9 | 重复优于耦合 | 耦合比重复更危险，因为重复你能看见，耦合你看不见 |
| 10 | input 是语言保留绑定 | 唯一写法，消除 step 接口与实现之间的歧义 |

### 10.2 大概率不可变（消除歧义）

| # | 决定 | 为什么大概率不可变 | 能动的余地 |
|---|------|-------------------|-----------|
| 11 | 只有 null，无 undefined | 两种空值是经典歧义源 | 数量不能变两个 |
| 12 | int 和 float 严格区分 | 隐式转换是 AI 生成 bug 的高发区 | 不如现在清晰 |
| 13 | 类型不强制 | 渐进式精确的核心 | 不能变成强制，也不能完全没有 |
| 14 | @lock 必须协商 | 没有协商就等于没有 | 协商的具体流程可以变，"必须停下"不能变 |
| 15 | fn 可以调 fn | 唯一耦合入口，路不堵死 | 如果未来发现更好的复用机制可以重新评估 |

### 10.3 可变（受众决定）

| # | 决定 | 为什么能变 |
|---|------|-----------|
| 16 | Rust 实现 | 可观测性不依赖实现语言，换语言痛苦但不破坏设计 |
| 17 | Actor 模型 | Actor 是状态方案之一，可替换，不影响三层结构 |
| 18 | 字符串可变 | 可变 vs 不可变是经典权衡，和 AI 可观测性无关 |
| 19 | TS 风格花括号 | 纯语法风格，换不影响语义 |
| 20 | fn 关键字 | 纯命名 |
| 21 | 包管理 | 明确留白 |
| 22 | 生态隔离 | 最可能随受众扩大而调整 |
| 23 | Actor 消息/状态/发送语法 | 语法层面，不影响核心 |

---

## 十一、决定记录

| # | 决定 | 内容 | 变更 |
|---|------|------|------|
| 1 | 第一原则 | 可观测性高于一切 | |
| 2 | 显式化原则 | step 和 feature 是本来就存在的，只是显式化 | |
| 3 | 重复优于耦合 | 宁可重复，不可耦合。唯一允许耦合的地方是 fn | v0.4 新增 |
| 4 | 三层结构 | feature（纯分组）> step（自包含：接口+实现）, fn（复用） | v0.4 修改 |
| 5 | step 不调 step | step 之间只通过 input/output 类型链传递数据 | v0.4 修改（原：fn 内部不可有 step） |
| 6 | feature 不引 feature | feature 是扁平目录，不可嵌套 | v0.4 新增 |
| 7 | fn 可以调 fn | 唯一允许耦合的地方，路不堵死 | v0.4 新增 |
| 8 | step 自包含 | step 有接口（input/output）和实现（fn:），看一个 step 就知道完整逻辑 | v0.4 新增 |
| 9 | input 语言保留绑定 | fn: 块内的 input 指向 step 声明的 input，唯一写法 | v0.4 新增 |
| 10 | 数据流靠类型链 | step 之间由类型系统保证连接，不由命名约定保证 | v0.4 新增 |
| 11 | 运行时语言 | Rust | |
| 12 | 观测策略 | 轻量全量（步骤+时间）+ 按需深挖（@observe） | |
| 13 | 步骤日志 | 只记录 step 执行时间，不记录值，开销极小 | |
| 14 | @observe | AI 的 console.log，生成 JSON，临时性，编译时剥离 | |
| 15 | 无 SQLite | 不使用外部数据库，观测数据写 JSON 文件 | |
| 16 | 多线程模型 | Actor 模型，可选，不缺不补 | |
| 17 | 空值 | 只有 null，无 undefined，必须显式声明 | |
| 18 | 数字类型 | int 和 float 严格区分 | |
| 19 | 字符串 | 可变 | |
| 20 | 数组 | 长度可变 | |
| 21 | 泛型 | 支持 | |
| 22 | 枚举 | 支持，可携带数据 | |
| 23 | 类型强制 | 不强制，渐进式精确，越清晰 AI 效率越高 | |
| 24 | dynamic | 占位符，AI 观测后可补成固定类型 | |
| 25 | dynamic 固化规则 | 只有确定的东西才固化，不确定的保持 dynamic，没有中间态 | v0.4 新增 |
| 26 | dynamic 记录 | @observe JSON 同时记录 declared_type 和 actual_type | |
| 27 | 语法风格 | TS 风格，花括号 | |
| 28 | 变量声明 | let 可变，const 常量 | |
| 29 | 函数关键字 | fn | |
| 30 | void | 存在，明确声明无返回，不写也合法 | |
| 31 | 函数版本哈希 | 编译时自动生成，文档绑定哈希，AI 发现文档是否过时 | |
| 32 | @lock | AI 看到必须停下协商，通过工具链拦截 | |
| 33 | @ 系列扩展 | 留白，用到了再加，不破坏现有设计 | |
| 34 | 包管理 | 第一版没有，留白 | |
| 35 | 生态依赖 | 不直接调用，需要则改造。代价显式记录 | v0.4 修改 |
| 36 | Actor 消息 | 类型消息，不用字符串，消除歧义 | |
| 37 | Actor 状态 | state {} 块，与临时变量分开 | |
| 38 | Actor 发送 | send Actor.Message {} 语法 | |
| 39 | feature 不可嵌套 | 纯分组，无状态，无实例化，不可嵌套 | v0.4 确认不可变 |
| 40 | feature 可选 | 小项目可省略 feature，直接写 step 序列 | |
| 41 | 职责分离 | feature 分组，step 执行，fn 复用，Actor 状态 | v0.4 修改 |
| 42 | 两种 fn | 公共 fn 是复用单元，fn: 是 step 私有实现 | v0.4 新增 |
| 43 | 语言名称 | Witness | |

---

*Witness Language — Working Draft 0.4 — 持续更新中*
