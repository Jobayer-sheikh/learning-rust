# Constant evaluation and const functions

A const function can be evaluated in a const context and can also run at runtime. Const contexts accept a subset of Rust operations. A const block requests compile-time evaluation for an expression.

## Example

```rust
const fn square(value: u32) -> u32 {
    value * value
}

const CAPACITY: usize = square(4) as usize;

fn main() {
    let data = [0_u8; CAPACITY];
    assert_eq!(data.len(), 16);
    assert_eq!(const { square(3) }, 9);
}
```

## Practice

Implement a const function counting down in a while loop to compute a sum. Use it to initialize a constant and call it with a runtime input.

**Check your work.** Input 4 yields 10 in both cases.

<details>
<summary>Hint</summary>

Use mutable local variables and a while loop that ends at zero.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/const_eval.html)

[Previous lesson](125-block-labels.md) · [Study guide](../README.md) · [Next lesson](127-thread-local.md)
