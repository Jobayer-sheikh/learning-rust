# Deref and deref coercion

Deref describes what a pointer-like value refers to. Deref coercion adapts a reference to a wrapper into a reference to its target when required. Implement Deref for pointer-like types whose target access is unsurprising.

## Example

```rust
fn characters(text: &str) -> usize {
    text.chars().count()
}

fn main() {
    let text = Box::new(String::from("café"));
    assert_eq!(characters(&text), 4);
}
```

## Practice

Use a boxed String with a function accepting &str. Check whether the same call works for &String.

**Check your work.** Both calls return the same length.

<details>
<summary>Hint</summary>

The compiler can follow successive deref coercions.

</details>

[Rust documentation](https://doc.rust-lang.org/std/ops/trait.Deref.html)

[Previous lesson](094-box.md) · [Study guide](../README.md) · [Next lesson](096-rc-and-weak.md)
