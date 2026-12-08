# Core, alloc, and no_std

A no_std crate uses core without the usual std prelude. Core supplies language-level building blocks and core library APIs. The alloc crate adds heap-backed types when the environment provides an allocator. A standalone executable may also need platform-specific startup and panic handling.

## Example

```rust
fn is_even(value: u32) -> bool {
    core::matches!(value % 2, 0)
}

fn main() {
    assert!(is_even(12));
    assert!(!is_even(7));
}
```

## Practice

Create a scratch library with cargo new --lib. Put #![no_std] at the beginning of src/lib.rs and move the parity function there as public.

**Check your work.** cargo check succeeds for the library with no dependency on std.

<details>
<summary>Hint</summary>

Leave main in the runnable baseline only. core works in both a std binary and a no_std library.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/names/preludes.html#the-no_std-attribute)

[Previous lesson](122-inline-assembly.md) · [Study guide](../README.md) · [Next lesson](124-variance.md)
