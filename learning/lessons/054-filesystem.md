# Files and filesystem operations

std::fs offers whole-file operations and File handles for streaming. read_to_string expects UTF-8 bytes. File creation and reads return I/O errors, including missing paths or insufficient permissions.

## Example

```rust
use std::{fs, io};

fn main() -> io::Result<()> {
    let manifest = fs::read_to_string("Cargo.toml")?;
    assert!(manifest.contains("[package]"));
    Ok(())
}
```

## Practice

In your scratch package, create an input.txt containing two lines and use fs::read_to_string to count them.

**Check your work.** A two-line input produces 2 and a missing path returns an I/O error.

<details>
<summary>Hint</summary>

Use lines().count() on the decoded string. This baseline reads the scratch package's Cargo.toml.

</details>

[Rust documentation](https://doc.rust-lang.org/std/fs/)

[Previous lesson](053-io.md) · [Study guide](../README.md) · [Next lesson](055-cli-and-env.md)
