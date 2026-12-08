# Slices

A slice views contiguous data with a runtime length. Borrow array or vector elements as `&[T]` or `&mut [T]`. A UTF-8 string slice requires byte bounds on character boundaries.

## Example

```rust
fn main() {
    let mut scores = [10, 20, 30, 40];
    let middle = &mut scores[1..3];
    middle[0] += 1;
    assert_eq!(scores, [10, 21, 30, 40]);
    assert_eq!("éclair".get(..2), Some("é"));
    assert_eq!("éclair".get(..1), None);
}
```

## Practice

Write head(values: &[i32], count: usize) -> Option<&[i32]> with bounds checking.

**Check your work.** On [3, 5, 7], count 2 yields the first two values and count 4 yields None.

<details>
<summary>Hint</summary>

Use values.get(..count).

</details>

[Rust documentation](https://doc.rust-lang.org/book/ch04-03-slices.html)

[Previous lesson](025-mutable-references.md) · [Study guide](../README.md) · [Next lesson](027-lifetimes.md)
