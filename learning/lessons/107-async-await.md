# Async functions and await

Calling an async function creates a future. Its body runs when that future is polled. Await can suspend the surrounding future until its dependency is ready. Real asynchronous I/O typically uses a runtime for timers, sockets, and task scheduling.

## Example

```rust
use std::{
    future::Future,
    task::{Context, Poll, Waker},
};

async fn doubled(value: u32) -> u32 {
    value * 2
}

async fn example() -> u32 {
    doubled(3).await + 1
}

fn main() {
    let mut future = std::pin::pin!(example());
    let mut context = Context::from_waker(Waker::noop());
    assert_eq!(future.as_mut().poll(&mut context), Poll::Ready(7));
}
```

## Practice

Add an async function that awaits twice and returns the sum. Keep it free of timers and runtime I/O.

**Check your work.** Polling the resulting immediate future gives Ready(10) for two uses of doubled(2) and doubled(3).

<details>
<summary>Hint</summary>

Await each call inside the async function. The no-op waker in this example is only for a future known to finish on its first poll.

</details>

[Rust documentation](https://doc.rust-lang.org/book/ch17-01-futures-and-syntax.html)

[Previous lesson](106-coordination.md) · [Study guide](../README.md) · [Next lesson](108-futures-and-wakers.md)
