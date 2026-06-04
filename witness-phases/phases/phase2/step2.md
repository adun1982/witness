# Step 2.2 — 步骤日志：文本流

## 上下文
读：SPEC.md 第四章（分层观测：步骤日志）

## 目标
实现 append-only 文本流日志，记录每个 step 的执行时间。
内存缓冲，批量写入，不阻塞执行。

## 具体任务

创建 `src/storage/mod.rs`：

```rust
use std::fs::{File, OpenOptions};
use std::io::Write;
use std::path::Path;

pub struct TextLog {
    file: File,
    buffer: Vec<String>,
    buffer_size: usize,
}

impl TextLog {
    pub fn new(path: &str) -> Self {
        // 确保目录存在
        if let Some(parent) = Path::new(path).parent() {
            std::fs::create_dir_all(parent).ok();
        }

        let file = OpenOptions::new()
            .create(true)
            .append(true)
            .open(path)
            .expect(&format!("无法打开日志文件: {}", path));

        TextLog {
            file,
            buffer: vec![],
            buffer_size: 100,  // 每 100 条 flush 一次
        }
    }

    /// 记录一个 step 的执行时间
    pub fn log_step(&mut self, feature: &str, step: &str, duration_us: u64) {
        let duration_ms = duration_us as f64 / 1000.0;
        let line = format!("[{}] step {} → {:.3}ms", feature, step, duration_ms);
        self.buffer.push(line);

        if self.buffer.len() >= self.buffer_size {
            self.flush();
        }
    }

    /// 批量写入
    pub fn flush(&mut self) {
        if self.buffer.is_empty() {
            return;
        }

        let content = self.buffer.join("\n") + "\n";
        self.file.write_all(content.as_bytes()).ok();
        self.file.flush().ok();
        self.buffer.clear();
    }

    /// 程序结束时确保写入
    pub fn close(&mut self) {
        self.flush();
    }
}

impl Drop for TextLog {
    fn drop(&mut self) {
        self.close();
    }
}
```

## 日志格式

```
[Orders] step load → 0.001ms
[Orders] step validate → 1.200ms
[Orders] step calculate → 0.500ms
[Orders] step save → 0.200ms
[Users] step load → 0.002ms
[Users] step authenticate → 0.300ms
```

每行一个 step，格式：`[feature] step name → Xms`

## 成功标准
```bash
cargo build
```
无报错即成功。

## 完成后
更新 STATUS.md：步骤改为 Step 2.3
进入 [step3.md](./step3.md)
