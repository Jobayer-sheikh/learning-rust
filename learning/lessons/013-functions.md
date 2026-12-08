# Functions

Function parameters declare their types, and `-> Type` specifies the return type. A trailing expression supplies the result. Use return to exit early.

## Example

```rust
fn discount(cents: u32, percent: u32) -> u32 {
    if percent > 100 {
        return cents;
    }
    cents - cents * percent / 100
}

fn main() {
    assert_eq!(discount(500, 20), 400);
}
```

## Practice

Write clamp_to_ten(value: i32) -> i32 with an early return for negative values.

**Check your work.** -2, 6, and 12 yield 0, 6, and 10.

<details>
<summary>Hint</summary>

After the guard, use value.min(10).

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/functions.html)

[Previous lesson](012-arrays.md) · [Study guide](../README.md) · [Next lesson](014-expressions.md)
