# Send and Sync

Send means a value can transfer ownership across threads. Sync means a shared reference to the value can transfer across threads. These auto traits usually follow from a type's fields. Rc is intended for single-threaded sharing.

## Example

```rust
use std::sync::Arc;

fn shareable<T: Send + Sync>(_: &T) {}

fn main() {
    let number = Arc::new(42);
    shareable(&number);
}
```

## Practice

Add compile-time checks for String, Rc<u32>, and Arc<u32>. Predict which checks fail and confirm with cargo check.

**Check your work.** String and Arc<u32> satisfy both checks. Rc<u32> does not.

<details>
<summary>Hint</summary>

Use separate functions with T: Send and T: Sync bounds.

</details>

[Rust documentation](https://doc.rust-lang.org/book/ch16-04-extensible-concurrency-sync-and-send.html)

[Previous lesson](099-threads.md) · [Study guide](../README.md) · [Next lesson](101-arc.md)
