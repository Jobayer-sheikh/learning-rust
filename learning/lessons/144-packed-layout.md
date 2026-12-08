# Packed layouts and unaligned reads

Repr(packed) can reduce field alignment and padding. A field may then need unaligned access. Creating a normal reference to a misaligned field is invalid. A raw borrow can address the field without creating a reference.

## Example

```rust
#[repr(C, packed)]
struct Record {
    kind: u8,
    value: u32,
}

fn main() {
    let record = Record { kind: 1, value: 42 };
    let pointer = &raw const record.value;
    // SAFETY: The field is initialized and live, and this API allows unaligned reads.
    assert_eq!(unsafe { pointer.read_unaligned() }, 42);
}
```

## Practice

Add a second u32 field and read it with the same raw borrow pattern.

**Check your work.** The read returns the newly initialized value without creating a field reference.

<details>
<summary>Hint</summary>

Use &raw const followed by read_unaligned inside a documented unsafe block.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/type-layout.html#the-alignment-modifiers)

[Previous lesson](143-unsafe-attributes.md) · [Study guide](../README.md) · [Next lesson](145-async-blocks.md)
