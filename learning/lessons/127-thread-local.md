# Thread-local storage

A thread-local key provides a different value for each thread. Use with to borrow its current-thread instance. Combining it with Cell allows simple per-thread counters.

## Example

```rust
use std::cell::Cell;

thread_local! {
    static COUNT: Cell<u32> = const { Cell::new(0) };
}

fn increment() -> u32 {
    COUNT.with(|count| {
        count.set(count.get() + 1);
        count.get()
    })
}

fn main() {
    assert_eq!(increment(), 1);
    assert_eq!(std::thread::spawn(increment).join().unwrap(), 1);
    assert_eq!(increment(), 2);
}
```

## Practice

Increment the main thread's counter twice and another thread's counter once.

**Check your work.** The threads observe 2 and 1 respectively.

<details>
<summary>Hint</summary>

Use separate calls to the same update function in each thread.

</details>

[Rust documentation](https://doc.rust-lang.org/std/thread/struct.LocalKey.html)

[Previous lesson](126-const-functions.md) · [Study guide](../README.md) · [Next lesson](128-non-exhaustive.md)
