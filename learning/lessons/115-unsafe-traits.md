# Unsafe traits and implementations

An unsafe trait sets invariants that implementations must satisfy. An unsafe impl records the implementor's responsibility. Reading the trait's documented contract is essential before writing an implementation.

## Example

```rust
use std::num::NonZeroU32;

/// # Safety
/// The value returned by get must be greater than zero.
unsafe trait Positive {
    fn get(&self) -> u32;
}

// SAFETY: NonZeroU32 always contains a nonzero integer.
unsafe impl Positive for NonZeroU32 {
    fn get(&self) -> u32 {
        NonZeroU32::get(*self)
    }
}

fn divide(numerator: u32, denominator: impl Positive) -> u32 {
    numerator / denominator.get()
}

fn main() {
    assert_eq!(divide(12, NonZeroU32::new(3).unwrap()), 4);
}
```

## Practice

Add a NonZeroU16 wrapper with a constructor rejecting zero. Implement Positive for it and describe the invariant in the safety comment.

**Check your work.** Construction with 0 returns None and the wrapper can provide the denominator for divide.

<details>
<summary>Hint</summary>

Use std::num::NonZeroU16 internally and widen to u32 in get.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/traits.html)

[Previous lesson](114-raw-pointers.md) · [Study guide](../README.md) · [Next lesson](116-unions.md)
