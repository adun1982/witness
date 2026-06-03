# Witness Language

**A language specification designed for the AI era.**

Witness is a working draft, **not an implementation**.

### Core Idea
Most programming languages are designed for humans, with AI added as an afterthought.  
Witness reverses this: **AI is the first-class citizen**.

Its central principle is radical observability: **Execution as Record**. Every meaningful thing that happens at runtime is automatically captured into a queryable, always-fresh fact store (text stream blackbox + built-in SQLite). This allows AI to stop guessing and start seeing reality.

### Philosophy
- Progressive Precision: Humans decide how precise they want to be. More clarity = lower cost for AI.
- Explicit human-AI collaboration boundaries (`@lock` and future @ annotations).
- One clear way to do important things.
- Built from real production pain points, not theory.

### Current Status
This is only a **language specification** (v0.2 Working Draft). 

I personally do not have the engineering capacity to implement it at this time. If you find this idea valuable and have the depth to build a real compiler/runtime (especially in Rust), I would be genuinely excited to see it come to life.

The name and design belong to the spec. Implementation credit belongs to whoever builds it.

Contributions, feedback, and discussions are warmly welcome.
