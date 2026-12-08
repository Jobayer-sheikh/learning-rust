# Tuples and unit

Tuples group a fixed number of values of potentially different types. Use numeric fields or destructuring. `(value,)` is a one-element tuple, and `()` is the unit type and its only value.

## Example

```rust
fn main() {
    let item = ("tea", 3_u32);
    let (name, quantity) = item;
    assert_eq!(item.0, name);
    assert_eq!(quantity, 3);
}
```

## Practice

Return a temperature and a unit from a function, then destructure the result.

**Check your work.** The two bindings contain 21.5 and "C".

<details>
<summary>Hint</summary>

Use (f64, &'static str) as the return type.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/types/tuple.html)

[Previous lesson](010-literals.md) · [Study guide](../README.md) · [Next lesson](012-arrays.md)
