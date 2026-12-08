# Running child processes

Command starts a child process and passes each argument separately. It can capture stdout, stderr, and the exit status. A successful spawn does not imply the child exited successfully.

## Example

```rust
use std::process::Command;

fn main() -> std::io::Result<()> {
    let output = Command::new("rustc").arg("--version").output()?;
    assert!(output.status.success());
    assert!(String::from_utf8_lossy(&output.stdout).starts_with("rustc "));
    Ok(())
}
```

## Practice

Ask rustc for an invalid command-line option and capture its output.

**Check your work.** The child exits unsuccessfully and stderr contains a diagnostic.

<details>
<summary>Hint</summary>

Run with an argument using .arg(...) and test !output.status.success().

</details>

[Rust documentation](https://doc.rust-lang.org/std/process/)

[Previous lesson](145-async-blocks.md) · [Study guide](../README.md) · [Next lesson](147-unsafe-cell.md)
