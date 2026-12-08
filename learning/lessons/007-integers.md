# Integer types and overflow

Integer types specify sign and width. The widths of `usize` and `isize` depend on the target. Choose checked, saturating, or wrapping arithmetic when overflow behavior matters.

## Example

```rust
fn main() {
    let value = 250_u8;
    assert_eq!(value.checked_add(10), None);
    assert_eq!(value.saturating_add(10), 255);
    assert_eq!(value.wrapping_add(10), 4);
}
```

## Practice

Subtract one from 0_u8 using each overflow strategy.

**Check your work.** The results are None, 0, and 255.

<details>
<summary>Hint</summary>

Use the matching *_sub methods.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/types/numeric.html)

[Previous lesson](006-static-items.md) · [Study guide](../README.md) · [Next lesson](008-floats.md)
