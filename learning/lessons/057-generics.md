# Generic types and functions

A generic parameter stands for a type chosen by the caller or inferred by the compiler. A single generic parameter requires the corresponding positions to share a type. A second parameter lets them vary independently.

## Example

```rust
struct Pair<T>(T, T);

fn first<T>(pair: Pair<T>) -> T {
    pair.0
}

fn main() {
    assert_eq!(first(Pair(7, 9)), 7);
    assert_eq!(first(Pair("tea", "rice")), "tea");
}
```

## Practice

Change Pair so its fields can have different types. Create one with "tea" and 3.

**Check your work.** The first field is &str and the second is an integer.

<details>
<summary>Hint</summary>

Declare Pair<L, R> and use a parameter for each field.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/generics.html)

[Previous lesson](056-time.md) · [Study guide](../README.md) · [Next lesson](058-traits.md)
