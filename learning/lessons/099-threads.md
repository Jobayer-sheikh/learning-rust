# Threads and scoped threads

The thread::spawn function starts independent work and ordinarily needs a closure with 'static captures. Joining retrieves its result. Thread scopes allow worker closures to borrow local data because all scoped workers finish before the scope ends.

## Example

```rust
use std::thread;

fn main() {
    let numbers = vec![1, 2, 3];
    let total = thread::scope(|scope| scope.spawn(|| numbers.iter().sum::<i32>()).join().unwrap());
    assert_eq!(total, 6);
}
```

## Practice

Split a slice into two halves and sum each half on its own scoped worker.

**Check your work.** For [1, 2, 3, 4], the combined total is 10.

<details>
<summary>Hint</summary>

Use split_at, spawn twice inside thread::scope, and join both workers.

</details>

[Rust documentation](https://doc.rust-lang.org/std/thread/)

[Previous lesson](098-cow.md) · [Study guide](../README.md) · [Next lesson](100-send-sync.md)
