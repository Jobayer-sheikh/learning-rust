# Booleans

`bool` is either true or false. `&&` and `||` skip the right-hand side when its value cannot change the answer. `!` negates a boolean.

## Example

```rust
fn main() {
    let readings = [6, 9];
    assert!(!readings.is_empty() && readings[0] > 5);
}
```

## Practice

Write can_enter(age, has_pass), requiring a pass or an age of at least 18.

**Check your work.** 17 without a pass fails. 17 with a pass and 18 without a pass succeed.

<details>
<summary>Hint</summary>

Combine the flag and the age comparison with OR.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/types/boolean.html)

[Previous lesson](008-floats.md) · [Study guide](../README.md) · [Next lesson](010-literals.md)
