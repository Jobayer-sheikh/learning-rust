# Futures, Poll, and wakers

Future::poll receives a pinned receiver and a context. Return Ready for a completed result or Pending when progress must wait. Before returning Pending, arrange for a wake when another poll can make progress. Production callers should let an executor react to that wake.

## Example

```rust
use std::{
    future::{Future, poll_fn},
    task::{Context, Poll, Waker},
};

fn main() {
    let mut polled = false;
    let mut future = std::pin::pin!(poll_fn(|context| {
        if polled {
            Poll::Ready(7)
        } else {
            polled = true;
            context.waker().wake_by_ref();
            Poll::Pending
        }
    }));
    let mut context = Context::from_waker(Waker::noop());
    assert_eq!(future.as_mut().poll(&mut context), Poll::Pending);
    assert_eq!(future.as_mut().poll(&mut context), Poll::Ready(7));
}
```

## Practice

Create a future using poll_fn that returns Pending twice before giving Ready(7).

**Check your work.** The first two polls are Pending and the third is Ready(7).

<details>
<summary>Hint</summary>

Capture a mutable counter and call context.waker().wake_by_ref() before each Pending.

</details>

[Rust documentation](https://doc.rust-lang.org/std/future/trait.Future.html)

[Previous lesson](107-async-await.md) · [Study guide](../README.md) · [Next lesson](109-pin.md)
