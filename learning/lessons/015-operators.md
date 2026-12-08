# Operators

Rust has arithmetic, comparison, bitwise, and assignment operators. Parentheses make grouping explicit. Integer division truncates toward zero.

## Example

```rust
fn main() {
    let mask = (1_u8 << 0) | (1_u8 << 2);
    assert_eq!(mask & (1 << 2), 4);
    assert_eq!(7 / 2, 3);
}
```

## Practice

Enable bits 1 and 3 in a byte and check whether bit 2 is set.

**Check your work.** The byte equals 10 and bit 2 is clear.

<details>
<summary>Hint</summary>

AND the byte with 1 << 2 and compare the result with zero.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/expressions/operator-expr.html)

[Previous lesson](014-expressions.md) · [Study guide](../README.md) · [Next lesson](016-ranges.md)
