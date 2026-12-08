# Const generics

A const generic is a compile-time value parameter. Array lengths are a common use. Stable Rust accepts N as a generic array length, while many derived expressions like N + 1 remain restricted in type positions.

## Example

```rust
fn size<T, const N: usize>(_: &[T; N]) -> usize {
    N
}

fn main() {
    assert_eq!(size(&[0, 1, 2]), 3);
    assert_eq!(size(&[false; 10]), 10);
}
```

## Practice

Write a function reverse accepting and returning an array of any length.

**Check your work.** [1, 2, 3] becomes [3, 2, 1] and an empty array stays empty.

<details>
<summary>Hint</summary>

Take mut values: [T; N], call values.reverse(), then return values.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/generics.html#const-generics)

[Previous lesson](061-generic-associated-types.md) · [Study guide](../README.md) · [Next lesson](063-impl-trait.md)
