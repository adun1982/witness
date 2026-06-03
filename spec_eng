# WITNESS Language Specification
> Version 0.2 — Working Draft  
> A language designed for the AI era — written like TS for humans, with eyes for AI.

---

## I. First Principles

The top-level design of Witness is not syntax, not efficiency, but **observability**.

All existing languages are designed on the assumption that the reader and writer of code is human. AI was crammed in later to use these tools. Witness inverts this — AI is the first-class citizen, humans are lightweight users.

- Criterion for syntax design: Can the execution process of this piece of code be fully observed?
- Reason for the type system to exist: To make the state of every value clearly inspectable at any moment
- Role of AI: The primary consumer of observable systems
- Ambiguity elimination first, human experience second

---

## II. Design Philosophy

### 2.1 Only One Way to Do Everything
Rules are few but strict. Multiple ways to do the same thing create ambiguity, and ambiguity is the root cause of AI generating incorrect code.

### 2.2 A Decision Is a Rule
Every specification in the language exists not because a certain syntax is naturally correct, but because someone made a decision. Argument seeks the right answer, but design has no right answer — only decisions.

### 2.3 Progressive Precision
We don't force everyone to the same level of precision. Precision is proportional to benefit; humans choose their own level of investment.

- **Beginner path**: Annotate nothing, use `dynamic` freely, as long as it runs, runtime will handle it
- **Expert path**: Annotate everything clearly, lowest AI inference cost, highest execution efficiency

This is not gradual typing (the TS direction). TS is progressive safety; Witness is **progressive AI efficiency**.

### 2.4 Everyone Is Thinking in the Wrong Direction
After the rise of AI, the industry's entire mindset has been: AI makes mistakes → AI isn't smart enough → bigger models / better prompts / more tools.

No one thinks the other way around: AI makes mistakes → AI can't see what happened → make what happened visible.

Everyone is trying to make AI smarter; no one is trying to make the world more transparent to AI. Witness is the first language to choose the latter.

---

## III. Runtime Architecture

### 3.1 Implementation Language: Rust
- Execution-as-record requires extremely low overhead; Rust can push overhead to the absolute minimum
- Multithreading is a first-class citizen, no GC pauses
- Rust's complexity is borne internally by the runtime; language users do not perceive it

### 3.2 Execution as Record
The runtime silently stores the result of every meaningful node, forming a fact-base of execution that AI can query at any time. AI doesn't need to be commanded to look it up — the gap between prediction and reality naturally attracts it to check.

Execution records are the latest documentation, never lagging behind. Comments are written by humans for humans and become outdated. Execution records are written by the runtime for AI and are always up to date.

### 3.3 Layered Record Architecture

| Layer | Description |
|------|------|
| Layer 1: Text Stream | The lowest level of the runtime. Written from the first byte of program startup. Captures crashes. Format is extremely minimal, recording only facts. Analogy: black box. |
| Layer 2: SQLite | Structured query layer, built into the language, not optional. Synchronized in real time from the text stream. AI queries go through here. If the program crashes, the text layer remains intact, and SQLite can be rebuilt from the text layer. |

SQLite is not an external tool, not an optional dependency. It exists from the very first moment the language is born.

If the system crashes, the text stream remains complete. After restart, SQLite is rebuilt from the text stream; AI queries are unaffected.

### 3.4 Execution Record Table Schema

```sql
CREATE TABLE executions (
    id           INTEGER PRIMARY KEY,
    timestamp    INTEGER,
    actor        TEXT,
    fn           TEXT,
    input        TEXT,
    output       TEXT,
    state_before TEXT,
    state_after  TEXT
)
```

AI queries directly using SQL; the first version does not need a dedicated query syntax.

### 3.5 Multithreading Model: Actor Model
Each Actor is an independent little world, communicating with the outside only through messages. AI itself is an Actor, communicating with the runtime as an equal.

```witness
actor OrderProcessor {
    state {
        count: int = 0
        last: dynamic = null
    }

    on Process(data: dynamic): void {
        this.state.count++
        this.state.last = data
        send Logger.Log { count: this.state.count }
    }
}
```

---

## IV. Type System

### 4.1 Core Principle: Progressive Precision
Type annotations are a performance optimization, not a mandatory rule. The clearer they are, the lower the AI inference cost. Fuzziness is the developer's own choice, with transparent cost.

### 4.2 Basic Types

| Type | Description |
|------|------|
| `int` | Integer, strictly distinguished from float, no implicit conversion allowed |
| `float` | Floating-point number |
| `string` | String, mutable |
| `bool` | Boolean |
| `null` | The only null value, no undefined, must be explicitly declared to be null |
| `Array<T>` | Variable length, supports generics |
| `dynamic` | Runtime type, see next section |

### 4.3 dynamic Type
`dynamic` is not `any`. `any` is giving up on types; `dynamic` is telling the runtime "you record the actual type."

```witness
let data: dynamic = apiCall()   // Valid, external data structure unknown
let data: dynamic = {}          // Valid, complex mutable structure
let data: dynamic = [1, 2, 3]  // Valid
```

Cost: `dynamic` buys flexibility but increases AI inference steps. Developers weigh the tradeoff themselves; the runtime faithfully records the inference cost.

### 4.4 Variable Declaration

```witness
let x = 1              // Mutable variable, type inferred
let x: int = 1         // Mutable variable, explicit type
const PI: float = 3.14 // Constant
```

### 4.5 Generics and Enums

```witness
// Generic
fn first<T>(arr: Array<T>): T { ... }

// Enum with data
enum Result {
    Success(data),
    Error(message)
}
```

---

## V. Functions

### 5.1 Basic Syntax

```witness
fn add(a: int, b: int): int {
    return a + b
}

// Parameter types can be omitted
fn process(data): void {
    // ...
}

// No return value, void can be omitted
fn log(msg: string) {
    // ...
}
```

### 5.2 Design Decisions

| Item | Decision |
|------|------|
| Keyword | `fn`, not `function`. One fewer character multiplied tens of thousands of times is real benefit; for AI context length it is real cost. |
| Parameter types | Optional. Annotations reduce runtime inference; omitting them lets the runtime record actual types. |
| Return type | Optional. Omitting it lets the runtime observe the actual return value. |
| `void` | Exists. Explicitly declares no return value, zero runtime inference. Omitting it is also valid; the runtime observes. |

### 5.3 Function Versioning and Documentation Consistency
At compile time, a content hash is generated for each function. Documentation is bound to this hash. When function content changes, the hash changes, and AI instantly sees that the documentation is outdated. No need for humans to manually maintain version numbers.

```witness
@version(a3f8c2)
@doc("Process special discount orders")
@lock
fn specialOrderProcess(orderId: string): void {
    // function body
}
```

---

## VI. Annotation System (@ Series)

`@` is Witness's collaborative protocol annotation system, defining the boundary between human and AI collaboration.

### 6.1 @lock
When AI sees `@lock`, it knows: stop here, consult with the human on how to change it, and only proceed after human confirmation.

Real problem solved: In large projects, AI quietly changes the underlying layer, no one knows, and hidden risks are buried. `@lock` ensures changes cannot happen quietly.

```witness
@lock
const specialOrderList = ['YY03001-260321-0041', 'YY13901-260326-0010']

@lock
fn coreSettlementLogic(order: dynamic): Result {
    // ...
}
```

### 6.2 Extension Directions (Undecided, Left Blank)

```witness
@lock       // Decided, must consult before changing
@notify     // Changing must notify humans, no confirmation needed (future)
@ai         // Humans don't need to care, AI has full authority (future)
@deprecated // Deprecation reminder (future)
```

The `@` series is inherently extensible — add when needed, without breaking any existing design.

---

## VII. AI Integration

### 7.1 How AI Works

**Traditional:**
```
Read code → Speculate → Predict result → Continue writing based on prediction
```
Every step is prediction; not a single step is real.

**Witness:**
```
Read code → Speculate → Discover runtime has real results → Actively compare → Continue writing based on facts
```

AI is not commanded to look it up; the gap between prediction and reality naturally attracts it to check. Just like a database has results, AI will naturally query it.

### 7.2 AI as an Actor
AI is not a tool hanging beside the language, but an equal Actor within the system, communicating with the runtime through messages.

### 7.3 Error Accumulation in Long Tasks
Length does not increase logical difficulty, but it increases the accumulation of missing facts. The longer the task, the greater the value of execution-as-record — every step's facts are anchored, and deviation has no chance to accumulate.

### 7.4 Human-Machine Collaboration Boundary
The `@` series annotations define the boundary of human and AI collaboration, written directly in the code, not relying on verbal agreements or comments.

---

## VIII. Relationship with Existing Ecosystem

Do not directly call Rust libraries or npm packages. Take the implementation you need and adapt it; do not directly depend on it. Direct calling means inheriting someone else's historical debt.

There is no package management system in the first version. Design it only when Witness truly has a second user.

---

## IX. Decision Record

| # | Decision | Content |
|---|------|------|
| 1 | First Principle | Observability above all |
| 2 | Runtime Language | Rust |
| 3 | Multithreading Model | Actor Model |
| 4 | Record Layer | Text stream (black box) + SQLite (built into language, not optional) |
| 5 | Null Value | Only null, no undefined, must be explicitly declared |
| 6 | Numeric Types | int and float strictly distinguished |
| 7 | String | Mutable |
| 8 | Array | Variable length |
| 9 | Generics | Supported |
| 10 | Enums | Supported, can carry data |
| 11 | Type Enforcement | Not enforced, progressive precision, the clearer the higher AI efficiency |
| 12 | dynamic | Valid, cost transparent, runtime records inference cost |
| 13 | Syntax Style | TS style, curly braces |
| 14 | Variable Declaration | let for mutable, const for constant |
| 15 | Function Keyword | fn |
| 16 | void | Exists, explicitly declares no return, omitting is also valid |
| 17 | Function Version Hash | Auto-generated at compile time, documentation bound to hash, AI detects outdated docs |
| 18 | @lock | AI must stop and consult; changes cannot happen quietly |
| 19 | @ Series Extension | Left blank, add when needed, does not break existing design |
| 20 | Package Management | None in first version, left blank |
| 21 | Ecosystem Dependencies | Do not directly call; adapt if needed |
| 22 | Actor Messages | Typed messages, not strings, eliminating ambiguity |
| 23 | Actor State | `state {}` block, separate from temporary variables, AI instantly knows what is persistent state |
| 24 | Actor Send | `send Actor.Message {}` syntax, explicit target and message type |
| 25 | Language Name | Witness |

---

*Witness Language — Working Draft 0.2 — Continuously updated*
