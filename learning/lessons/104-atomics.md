# Atomics and memory ordering

Atomic operations access a shared value indivisibly. Relaxed order preserves atomicity for the value and provides no cross-location synchronization. Acquire and Release can synchronize publication when correctly paired. SeqCst adds a total order for sequentially consistent operations.

## Example

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

fn main() {
    let count = AtomicUsize::new(0);
    assert_eq!(count.fetch_add(1, Ordering::Relaxed), 0);
    assert_eq!(count.load(Ordering::Relaxed), 1);
}
```

## Practice

Spawn two scoped workers that each add 100 to an AtomicUsize. Read it after both workers finish.

**Check your work.** The final count is 200.

<details>
<summary>Hint</summary>

Use fetch_add with Relaxed for this independent counter and read only after joining.

</details>

[Rust documentation](https://doc.rust-lang.org/std/sync/atomic/)

[Previous lesson](103-channels.md) · [Study guide](../README.md) · [Next lesson](105-one-time-initialization.md)
