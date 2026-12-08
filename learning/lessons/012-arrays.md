# Arrays

An array `[T; N]` contains exactly N values of one type, and N is part of the type. Indexing checks bounds. The get method represents an invalid index as None.

## Example

```rust
fn main() {
    let mut scores = [0_u32; 3];
    scores[1] = 10;
    assert_eq!(scores, [0, 10, 0]);
    assert_eq!(scores.get(3), None);
}
```

## Practice

Write a function accepting [u32; 3] and returning its middle value.

**Check your work.** For [8, 5, 12], it yields 5.

<details>
<summary>Hint</summary>

Indices begin at zero.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/types/array.html)

[Previous lesson](011-tuples.md) · [Study guide](../README.md) · [Next lesson](013-functions.md)
