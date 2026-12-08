# MaybeUninit and initialization

MaybeUninit<T> represents storage that may lack a valid T. Initialize with write and call assume_init only after all required data is valid. Dropping MaybeUninit does not run T's destructor.

## Example

```rust
use std::mem::MaybeUninit;

fn main() {
    let mut slot = MaybeUninit::<u32>::uninit();
    slot.write(9);
    // SAFETY: write initialized the entire u32 immediately above.
    let value = unsafe { slot.assume_init() };
    assert_eq!(value, 9);
}
```

## Practice

Write a String into MaybeUninit, take ownership with assume_init, then check its content.

**Check your work.** The extracted value equals "tea" and drops normally at scope end.

<details>
<summary>Hint</summary>

Initialize once with write and consume the slot with assume_init.

</details>

[Rust documentation](https://doc.rust-lang.org/std/mem/union.MaybeUninit.html)

[Previous lesson](118-ffi.md) · [Study guide](../README.md) · [Next lesson](120-phantom-data.md)
