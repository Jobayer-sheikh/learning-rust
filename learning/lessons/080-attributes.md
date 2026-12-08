# Attributes and lint levels

An outer attribute #[...] applies to the following item. An inner attribute #![...] applies to the enclosing item or crate. Lint levels include allow, warn, deny, and forbid.

## Example

```rust
#[allow(dead_code)]
fn demonstration_only() -> u32 {
    7
}

fn main() {
    assert_eq!(2 + 2, 4);
}
```

## Practice

Remove the allow attribute from the function and run cargo check, then call the function to clear the warning.

**Check your work.** First you see a dead_code warning, then it disappears.

<details>
<summary>Hint</summary>

The warning is caused by the unused helper.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/attributes.html)

[Previous lesson](079-imports-and-reexports.md) · [Study guide](../README.md) · [Next lesson](081-conditional-compilation.md)
