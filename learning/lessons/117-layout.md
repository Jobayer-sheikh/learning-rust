# Type layout and repr

Rust's default layout permits changes including field reordering. Repr(C) supplies C-style field layout and padding rules for structs. Repr(transparent) lets a qualifying wrapper inherit the layout and ABI of its single relevant field.

## Example

```rust
#[repr(transparent)]
struct Id(u32);

fn main() {
    assert_eq!(std::mem::size_of::<Id>(), std::mem::size_of::<u32>());
    assert_eq!(std::mem::align_of::<Id>(), std::mem::align_of::<u32>());
}
```

## Practice

Find the size, alignment, and second-field offset of a repr(C) struct with u8 then u32. Record your target's values.

**Check your work.** On typical targets with u32 alignment 4, the offset is 4 and the size is 8.

<details>
<summary>Hint</summary>

Use size_of, align_of, and offset_of!.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/type-layout.html)

[Previous lesson](116-unions.md) · [Study guide](../README.md) · [Next lesson](118-ffi.md)
