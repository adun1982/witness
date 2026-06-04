# Step 6.2 — @version 哈希生成和对比

## 上下文
读：SPEC.md 第六章（函数版本与文档一致性）、phases/phase6/step1.md（CLI check 命令）

## 目标
编译时给每个 fn 生成内容哈希。
@version 注解绑定哈希。
AI 对比当前哈希和 @version 中的哈希，发现文档是否过时。

## 具体任务

### 1. 添加 md5 依赖

在 `Cargo.toml` 添加：
```toml
md-5 = "0.10"
```

### 2. 实现哈希生成

在 `src/runtime/mod.rs` 中添加：

```rust
use md5::{Digest, Md5};

/// 生成 fn 的内容哈希
pub fn hash_fn(fn_decl: &FnDecl) -> String {
    // 把函数 body 序列化成字符串，然后生成哈希
    let content = format!("{:?}", fn_decl.body);
    let mut hasher = Md5::new();
    hasher.update(content.as_bytes());
    let result = hasher.finalize();
    // 取前 6 位，够用
    format!("{:x}", result)[..6].to_string()
}

/// 生成 step 的内容哈希
pub fn hash_step(step: &StepDecl) -> String {
    let content = format!("{:?}", step.body);
    let mut hasher = Md5::new();
    hasher.update(content.as_bytes());
    let result = hasher.finalize();
    format!("{:x}", result)[..6].to_string()
}
```

### 3. 实现 @version 对比

```rust
fn check_version_mismatch(program: &Program) {
    // 检查所有 fn
    let all_fns: Vec<&FnDecl> = program.fns.iter()
        .chain(program.features.iter().flat_map(|f| f.fns.iter()))
        .collect();

    for fn_decl in &all_fns {
        let current_hash = hash_fn(fn_decl);

        // 查找 @version 注解
        let version_ann = fn_decl.annotations.iter()
            .find(|a| a.name == "version");

        // 查找 @doc 注解
        let doc_ann = fn_decl.annotations.iter()
            .find(|a| a.name == "doc");

        println!("[HASH] fn {} → {}", fn_decl.name, current_hash);

        match (version_ann, doc_ann) {
            (Some(version), Some(doc)) => {
                let recorded_hash = version.value.as_deref().unwrap_or("");
                let doc_text = doc.value.as_deref().unwrap_or("");

                if recorded_hash == current_hash {
                    println!("[DOC] {}：文档版本一致 ✓", fn_decl.name);
                    println!("[DOC] 文档：{}", doc_text);
                } else {
                    println!("[DOC] {}：文档已过时！", fn_decl.name);
                    println!("[DOC] 代码哈希 {}，文档哈希 {}", current_hash, recorded_hash);
                    println!("[DOC] 请更新 @version({}) 并同步文档", current_hash);
                }
            }
            (None, Some(_)) => {
                println!("[DOC] {}：有文档但无版本记录，建议加 @version({})",
                    fn_decl.name, current_hash);
            }
            (Some(version), None) => {
                let recorded_hash = version.value.as_deref().unwrap_or("");
                if recorded_hash != current_hash {
                    println!("[DOC] {}：@version 不匹配，代码已变更", fn_decl.name);
                }
            }
            (None, None) => {
                // 无文档无版本，不提示
            }
        }
    }
}
```

### 4. 集成到 CLI

在 `check` 命令中，`--version-mismatch` 触发哈希对比：

```bash
witness check --version-mismatch
```

输出：
```
[HASH] fn add → a3f8c2
[DOC] add：文档版本一致 ✓
[DOC] 文档：把两个整数相加

[HASH] fn process → b9d4e1
[DOC] process：文档已过时！
[DOC] 代码哈希 b9d4e1，文档哈希 a3f8c2
[DOC] 请更新 @version(b9d4e1) 并同步文档
```

## 成功标准
```bash
cargo build
witness check --version-mismatch
```
正确输出每个 fn 的哈希和文档状态。

## 完成后
更新 STATUS.md：步骤改为 Step 6.3
进入 [test.md](./test.md)
