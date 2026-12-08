# Fn, FnMut, and FnOnce

FnOnce allows one call and can consume captured values. FnMut allows repeated calls through mutable access. Fn also permits calls through shared access. Choose the least restrictive bound that supports your call pattern.

## Example

```rust
fn twice(mut operation: impl FnMut()) {
    operation();
    operation();
}

fn main() {
    let mut count = 0;
    twice(|| count += 1);
    assert_eq!(count, 2);
}
```

## Practice

Write apply_once accepting FnOnce. Pass a closure that returns and consumes an owned String.

**Check your work.** The result is the original string and the example compiles.

<details>
<summary>Hint</summary>

Return the captured String directly from a move closure.

</details>

[Rust documentation](https://doc.rust-lang.org/std/ops/trait.FnOnce.html)

[Previous lesson](070-closures.md) · [Study guide](../README.md) · [Next lesson](072-function-pointers.md)
