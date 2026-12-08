# Compiler diagnostics

Read the first error, inspect its highlighted span, and use rustc --explain followed by the code to see more context.

## Example

```rust
fn main() {
    let score: u32 = 42;
    assert_eq!(score + 1, 43);
}
```

## Practice

Replace 42 with "42", run cargo check, read E0308, and fix the program while keeping the input as text.

**Check your work.** The assertion succeeds again.

<details>
<summary>Hint</summary>

Parse the string with .parse::<u32>().expect("numeric score").

</details>

[Rust documentation](https://doc.rust-lang.org/book/ch01-02-hello-world.html)

[Previous lesson](002-cargo-basics.md) · [Study guide](../README.md) · [Next lesson](004-bindings.md)
