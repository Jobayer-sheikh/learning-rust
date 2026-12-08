# File paths

Path borrows a filesystem path and PathBuf owns one. Join components using Path methods so the platform supplies the right separators. A path can contain platform-native text that cannot be represented as UTF-8.

## Example

```rust
use std::path::PathBuf;

fn main() {
    let path = PathBuf::from("reports").join("weekly.txt");
    assert_eq!(
        path.extension().and_then(|extension| extension.to_str()),
        Some("txt")
    );
}
```

## Practice

Build a path for reports/weekly.txt and change its extension to md.

**Check your work.** The final filename is weekly.md.

<details>
<summary>Hint</summary>

Use PathBuf::join and set_extension.

</details>

[Rust documentation](https://doc.rust-lang.org/std/path/)

[Previous lesson](051-sorting-searching.md) · [Study guide](../README.md) · [Next lesson](053-io.md)
