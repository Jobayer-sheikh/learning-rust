# Bindings, mutability, and shadowing

`let` binds a name, `let mut` permits reassignment, and another `let` with the same name starts a new binding that can have a different type.

## Example

```rust
fn main() {
    let mut count = 2;
    count += 1;
    let count = count.to_string();
    assert_eq!(count, "3");
}
```

## Practice

Bind "  Rust  " and shadow it with the trimmed text, then with its length.

**Check your work.** The final binding equals 4.

<details>
<summary>Hint</summary>

Use trim() and len() on successive bindings.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/statements.html)

[Previous lesson](003-diagnostics.md) · [Study guide](../README.md) · [Next lesson](005-constants.md)
