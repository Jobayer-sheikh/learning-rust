# Type inference, casts, and coercions

The compiler infers types from context. An explicit cast using as can truncate numeric values. A coercion automatically adapts compatible types at supported locations such as function arguments.

## Example

```rust
fn count(values: &[u8]) -> usize {
    values.len()
}

fn main() {
    let bytes = [9_u8, 10];
    assert_eq!(count(&bytes), 2);
    assert!(u8::try_from(300_u16).is_err());
    assert_eq!(300_u16 as u8, 44);
}
```

## Practice

Convert a u16 into an Option<u8> without truncation.

**Check your work.** 255 gives Some(255) and 256 gives None.

<details>
<summary>Hint</summary>

Call u8::try_from(value).ok().

</details>

[Rust documentation](https://doc.rust-lang.org/reference/type-coercions.html)

[Previous lesson](019-while-for.md) · [Study guide](../README.md) · [Next lesson](021-formatting.md)
