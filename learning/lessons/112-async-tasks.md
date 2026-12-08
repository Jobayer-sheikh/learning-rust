# Async tasks, cancellation, and runtimes

A runtime usually drives tasks and offers timers and asynchronous I/O. Concurrent futures can interleave progress without necessarily running in parallel. Dropping an unfinished future cancels that future's remaining work. A separately spawned task's handle may follow different rules depending on the runtime.

## Example

```rust
use std::cell::Cell;

fn main() {
    let counter = Cell::new(0);
    let future = async { counter.set(counter.get() + 1) };
    drop(future);
    assert_eq!(counter.get(), 0);
}
```

## Practice

Create two futures that update the counter. Poll one to completion and drop the other without polling.

**Check your work.** Exactly one update is observed.

<details>
<summary>Hint</summary>

Put the update inside the async body and use Cell to count updates.

</details>

[Rust documentation](https://doc.rust-lang.org/book/ch17-02-concurrency-with-async.html)

[Previous lesson](111-async-traits.md) · [Study guide](../README.md) · [Next lesson](113-unsafe-rust.md)
