# Pattern binding modes

Matching through a shared or mutable reference can give inner bindings reference types through match ergonomics. By-value patterns may move non-Copy fields. Rust 2024 limits where explicit ref, ref mut, mut, and reference patterns can appear.

## Example

```rust
fn main() {
    let item = Some(String::from("tea"));
    if let Some(text) = &item {
        let borrowed: &String = text;
        assert_eq!(borrowed, "tea");
    }
    assert!(item.is_some());
}
```

## Practice

Match a mutable reference to Some(String), append an exclamation mark through the binding, and inspect the original Option.

**Check your work.** The original holds "tea!".

<details>
<summary>Hint</summary>

Match if let Some(text) = &mut item and call text.push('!').

</details>

[Rust documentation](https://doc.rust-lang.org/reference/patterns.html#binding-modes)

[Previous lesson](035-patterns.md) · [Study guide](../README.md) · [Next lesson](037-if-let-while-let.md)
