# UnsafeCell and aliasing

UnsafeCell is the primitive behind interior mutability. It relaxes immutability for data behind shared references. It does not relax the uniqueness of mutable references and does not synchronize concurrent accesses.

## Example

```rust
use std::cell::UnsafeCell;

fn main() {
    let cell = UnsafeCell::new(2_u32);
    let raw = cell.get();
    // SAFETY: This is single-threaded and there are no references to the stored value.
    unsafe { *raw = 7 };
    assert_eq!(cell.into_inner(), 7);
}
```

## Practice

Change the example to perform two writes with no outstanding references to the contents, then read the final value.

**Check your work.** The last write is observed, with the mutation still confined to one thread.

<details>
<summary>Hint</summary>

Use UnsafeCell::get to obtain the raw pointer and maintain the stated safety conditions.

</details>

[Rust documentation](https://doc.rust-lang.org/std/cell/struct.UnsafeCell.html)

[Previous lesson](146-processes.md) · [Study guide](../README.md) · [Next lesson](148-termination.md)
