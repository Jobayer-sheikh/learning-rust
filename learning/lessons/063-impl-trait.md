# Impl Trait

Impl Trait in argument position is shorthand for a generic parameter with a bound. In return position it hides one concrete type behind the listed bounds. The return paths must use the same concrete type.

## Example

```rust
fn even_numbers(limit: u32) -> impl Iterator<Item = u32> {
    (0..limit).filter(|number| number % 2 == 0)
}

fn main() {
    assert_eq!(even_numbers(7).collect::<Vec<_>>(), [0, 2, 4, 6]);
}
```

## Practice

Return an iterator yielding the odd numbers below a supplied limit.

**Check your work.** Limit 8 yields [1, 3, 5, 7].

<details>
<summary>Hint</summary>

Filter a range and return impl Iterator<Item = u32>.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/types/impl-trait.html)

[Previous lesson](062-const-generics.md) · [Study guide](../README.md) · [Next lesson](064-trait-objects.md)
