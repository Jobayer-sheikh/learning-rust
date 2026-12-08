# Ranges

`a..b` excludes b and `a..=b` includes b. You can omit one or both endpoints when slicing. Bounded integer ranges can be used in loops.

## Example

```rust
fn main() {
    assert!((1..=3).contains(&3));
    assert!(!(1..3).contains(&3));
    assert_eq!(&[10, 20, 30][..2], &[10, 20]);
}
```

## Practice

Take the last two elements of [1, 2, 3, 4] and sum an inclusive range from 2 through 4.

**Check your work.** The slice is [3, 4] and the sum is 9.

<details>
<summary>Hint</summary>

Use [2..] for the slice and 2..=4 for the range.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/expressions/range-expr.html)

[Previous lesson](015-operators.md) · [Study guide](../README.md) · [Next lesson](017-if-else.md)
