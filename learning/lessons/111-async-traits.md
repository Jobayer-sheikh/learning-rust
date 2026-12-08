# Async trait methods

A trait can declare an async method, allowing generic callers to await its result. Such a method cannot be directly dispatched through a dyn trait object. Public APIs that need Send futures can express the requirement with an explicit return-position impl Future + Send.

## Example

```rust
use std::{
    future::Future,
    task::{Context, Poll, Waker},
};

trait Source {
    async fn read(&self) -> &'static str;
}

struct Local;

impl Source for Local {
    async fn read(&self) -> &'static str {
        "tea"
    }
}

fn main() {
    let mut future = std::pin::pin!(Local.read());
    let mut context = Context::from_waker(Waker::noop());
    assert_eq!(future.as_mut().poll(&mut context), Poll::Ready("tea"));
}
```

## Practice

Implement Source for another type returning "rice" and read it through a generic async helper.

**Check your work.** The helper completes with "rice".

<details>
<summary>Hint</summary>

Accept source: &impl Source and await source.read().

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/associated-items.html)

[Previous lesson](110-async-closures.md) · [Study guide](../README.md) · [Next lesson](112-async-tasks.md)
