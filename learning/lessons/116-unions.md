# Unions

Union fields overlap in memory. Writing a field is generally safe, but reading a field is unsafe because Rust does not track which interpretation is currently valid. Use a separate tag if the active interpretation can vary.

## Example

```rust
#[repr(C)]
union Number {
    integer: u32,
    decimal: f32,
}

fn main() {
    let number = Number { integer: 42 };
    // SAFETY: The integer field was initialized and nothing has overwritten it.
    assert_eq!(unsafe { number.integer }, 42);
}
```

## Practice

Construct a second union value by initializing the decimal field, then read that same field with a documented safety comment.

**Check your work.** The second read yields 1.5.

<details>
<summary>Hint</summary>

Keep each read tied to the field that was initialized.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/unions.html)

[Previous lesson](115-unsafe-traits.md) · [Study guide](../README.md) · [Next lesson](117-layout.md)
