# Async blocks and async move

An async block creates a future whose eventual output is the block's final expression. Use async move to transfer captures by value into the future when it needs to outlive the scope creating those captures.

## Example

```rust
use std::{
    future::Future,
    task::{Context, Poll, Waker},
};

fn main() {
    let future = {
        let text = String::from("tea");
        async move { text.len() }
    };
    let mut future = std::pin::pin!(future);
    let mut context = Context::from_waker(Waker::noop());
    assert_eq!(future.as_mut().poll(&mut context), Poll::Ready(3));
}
```

## Practice

Remove move and inspect the lifetime error. Then restore it and return the uppercase version of the owned String from the future.

**Check your work.** The future completes with "TEA" and the original string stays scoped within the block creating the future.

<details>
<summary>Hint</summary>

Return text.to_uppercase() as the last expression in the async move block.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/expressions/block-expr.html#async-blocks)

[Previous lesson](144-packed-layout.md) · [Study guide](../README.md) · [Next lesson](146-processes.md)
