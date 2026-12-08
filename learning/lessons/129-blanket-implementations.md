# Blanket implementations and reusable bounds

A blanket implementation implements a trait for an entire family of types. A marker trait with supertraits and a matching blanket impl can express a reusable group of bounds in stable Rust.

## Example

```rust
trait Key: Eq + std::hash::Hash {}

impl<T: Eq + std::hash::Hash> Key for T {}

fn same_key<T: Key>(left: &T, right: &T) -> bool {
    left == right
}

fn main() {
    assert!(same_key(&"tea", &"tea"));
    assert!(!same_key(&3, &4));
}
```

## Practice

Create a marker trait PrintableKey requiring Display and Eq. Define a function needing that trait and call it with a number and a string.

**Check your work.** Both calls compile and produce formatted keys.

<details>
<summary>Hint</summary>

Declare the supertraits and implement PrintableKey for every T satisfying both.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/implementations.html)

[Previous lesson](128-non-exhaustive.md) · [Study guide](../README.md) · [Next lesson](130-trait-upcasting.md)
