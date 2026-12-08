# Async closures

An async closure creates a future each time it is called. The future can borrow from the closure's captures. The AsyncFn family models how an async callable borrows, mutably borrows, or consumes its captures.

## Example

```rust
use std::{
    future::Future,
    task::{Context, Poll, Waker},
};

fn main() {
    let name = String::from("tea");
    let label = async || name.len();
    let mut future = std::pin::pin!(label());
    let mut context = Context::from_waker(Waker::noop());
    assert_eq!(future.as_mut().poll(&mut context), Poll::Ready(3));
}
```

## Practice

Add a second call that passes a suffix and returns a formatted string. Await it before the borrowed environment ends.

**Check your work.** For "tea" and "time", the new result is "tea time".

<details>
<summary>Hint</summary>

Add a closure parameter and use format! inside the async closure.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/expressions/closure-expr.html)

[Previous lesson](109-pin.md) · [Study guide](../README.md) · [Next lesson](111-async-traits.md)
