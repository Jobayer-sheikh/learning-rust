# OnceLock and LazyLock

OnceLock initializes shared data at most once successfully. LazyLock runs a stored initializer when first accessed. These are useful for building runtime data behind safe static values.

## Example

```rust
use std::sync::{LazyLock, OnceLock};

static SETTING: OnceLock<String> = OnceLock::new();
static NUMBERS: LazyLock<Vec<u8>> = LazyLock::new(|| vec![2, 4, 6]);

fn main() {
    assert_eq!(SETTING.get_or_init(|| String::from("tea")), "tea");
    assert_eq!(NUMBERS.as_slice(), &[2, 4, 6]);
}
```

## Practice

Call get_or_init first with "tea" and then with "rice". Add a separate LazyLock containing a vector and read it twice.

**Check your work.** Both OnceLock calls return "tea" and both lazy reads see the same vector.

<details>
<summary>Hint</summary>

Use an immutable static for each shared cell.

</details>

[Rust documentation](https://doc.rust-lang.org/std/sync/struct.OnceLock.html)

[Previous lesson](104-atomics.md) · [Study guide](../README.md) · [Next lesson](106-coordination.md)
