# Dynamically sized types

Str, slices, and trait objects lack a single compile-time size for all values. They are commonly used behind pointers with metadata. Generic type parameters implicitly require Sized unless relaxed with ?Sized.

## Example

```rust
fn byte_size<T: ?Sized>(value: &T) -> usize {
    std::mem::size_of_val(value)
}

fn main() {
    let values: &[u16] = &[1, 2, 3];
    assert_eq!(byte_size(values), 6);
}
```

## Practice

Pass both a slice and a string slice to byte_size.

**Check your work.** An array of four u8 elements as a slice reports 4, and "tea" reports 3.

<details>
<summary>Hint</summary>

Borrow the full array range or explicitly annotate your slice type.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/dynamically-sized-types.html)

[Previous lesson](120-phantom-data.md) · [Study guide](../README.md) · [Next lesson](122-inline-assembly.md)
