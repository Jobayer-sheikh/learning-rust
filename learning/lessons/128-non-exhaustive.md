# Non-exhaustive types

Non_exhaustive allows a public enum to gain variants or a public struct to gain fields with fewer compatibility breaks. Code in a dependent crate must include a fallback when matching a non-exhaustive enum.

## Example

```rust
#[non_exhaustive]
pub enum Status {
    Ready,
    Busy,
}

fn main() {
    let status = Status::Ready;
    let text = match status {
        Status::Ready => "ready",
        Status::Busy => "busy",
    };
    assert_eq!(text, "ready");
}
```

## Practice

Move Status to the scratch library and import it into the binary. Try an exhaustive match with only the two present variants, then add a fallback.

**Check your work.** The dependent binary requires a wildcard arm and compiles after adding it.

<details>
<summary>Hint</summary>

A binary and a library in the same package are still distinct crates.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/attributes/type_system.html)

[Previous lesson](127-thread-local.md) · [Study guide](../README.md) · [Next lesson](129-blanket-implementations.md)
