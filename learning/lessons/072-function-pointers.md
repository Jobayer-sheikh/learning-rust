# Function pointers

A function item can coerce to a function pointer written fn(Args) -> Output. Noncapturing closures can coerce to a compatible function pointer. Capturing closures need another representation.

## Example

```rust
fn double(value: i32) -> i32 {
    value * 2
}

fn main() {
    let operation: fn(i32) -> i32 = double;
    assert_eq!(operation(4), 8);
    let increment: fn(i32) -> i32 = |value| value + 1;
    assert_eq!(increment(4), 5);
}
```

## Practice

Create an array of functions that double and triple a number, then run both on 4.

**Check your work.** The results are 8 and 12.

<details>
<summary>Hint</summary>

Give the array the element type fn(i32) -> i32.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/types/function-pointer.html)

[Previous lesson](071-closure-traits.md) · [Study guide](../README.md) · [Next lesson](073-iterators.md)
