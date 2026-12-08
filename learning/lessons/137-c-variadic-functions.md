# C-variadic functions

Rust 1.99 stabilized C-variadic function definitions for supported ABIs. The function's C-style caller must pass the exact types and number of arguments the function expects. Default C argument promotions apply, so use an explicit c_int in this exercise.

## Example

```rust
use std::ffi::c_int;

// SAFETY contract for callers: pass exactly one variadic argument of type c_int.
unsafe extern "C" fn single(_marker: c_int, mut args: ...) -> c_int {
    // SAFETY: Both the position and type follow the documented calling contract.
    unsafe { args.next_arg::<c_int>() }
}

fn main() {
    // SAFETY: The single variadic argument is a c_int.
    let value = unsafe { single(0, 7 as c_int) };
    assert_eq!(value, 7);
}
```

## Practice

Write a variant that accepts two variadic C integers and adds them. Document the two-argument contract at the definition and the call site.

**Check your work.** Passing 12 and 13 returns 25.

<details>
<summary>Hint</summary>

Call VaList::next_arg::<c_int>() twice, only with call sites that pass both values as c_int.

</details>

[Rust documentation](https://doc.rust-lang.org/releases.html#version-1990-2026-10-01)

[Previous lesson](136-cfg-select.md) · [Study guide](../README.md) · [Next lesson](138-turbofish.md)
