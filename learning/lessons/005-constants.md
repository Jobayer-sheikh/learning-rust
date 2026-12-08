# Constants

A `const` has an explicit type and a compile-time value. It can be declared inside a function or at module scope.

## Example

```rust
const SECONDS_PER_HOUR: u32 = 60 * 60;

fn main() {
    assert_eq!(2 * SECONDS_PER_HOUR, 7_200);
}
```

## Practice

Add a constant for seconds per day and convert three days to seconds.

**Check your work.** The answer is 259,200.

<details>
<summary>Hint</summary>

Multiply the hourly constant by 24.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/constant-items.html)

[Previous lesson](004-bindings.md) · [Study guide](../README.md) · [Next lesson](006-static-items.md)
