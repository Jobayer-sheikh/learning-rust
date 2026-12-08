# Raw pointers and provenance

Raw pointers use *const T or *mut T. Dereferencing is unsafe and requires valid provenance, alignment, a live allocation, and access compatible with aliasing rules. Forming a raw pointer is separate from dereferencing it.

## Example

```rust
fn main() {
    let value = 17_u32;
    let pointer = std::ptr::from_ref(&value);
    // SAFETY: The pointer comes from a live, aligned reference to value.
    assert_eq!(unsafe { *pointer }, 17);
}
```

## Practice

Point at the second element of a local array, then use the pointer inside the array's scope.

**Check your work.** The read returns the second element.

<details>
<summary>Hint</summary>

Use std::ptr::from_ref(&values[1]) to derive the pointer from a live reference.

</details>

[Rust documentation](https://doc.rust-lang.org/std/ptr/)

[Previous lesson](113-unsafe-rust.md) · [Study guide](../README.md) · [Next lesson](115-unsafe-traits.md)
