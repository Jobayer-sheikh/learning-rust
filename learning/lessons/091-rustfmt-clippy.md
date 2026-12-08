# Rustfmt and Clippy

Rustfmt formats Rust source. Clippy runs additional lints that can identify maintainability issues and some bugs. Both integrate with Cargo.

## Example

```rust
fn main() {
    let words = ["rust", "tea"];
    assert!(!words.is_empty());
}
```

## Practice

Change the indentation and use len() == 0 in a check. Run cargo fmt and cargo clippy, then apply the lint suggestion.

**Check your work.** Formatting is restored and the check uses is_empty().

<details>
<summary>Hint</summary>

Use cargo fmt --check to verify formatting without changing files.

</details>

[Rust documentation](https://doc.rust-lang.org/clippy/usage.html)

[Previous lesson](090-rustdoc.md) · [Study guide](../README.md) · [Next lesson](092-profiles.md)
