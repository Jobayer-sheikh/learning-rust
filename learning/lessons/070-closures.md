# Closures and captures

A closure can capture values from its surroundings. Rust infers whether it uses a shared borrow, mutable borrow, or ownership. Move captures by value and is useful when the closure must outlive the enclosing stack frame.

## Example

```rust
fn main() {
    let factor = 3;
    let scale = |value| value * factor;
    assert_eq!(scale(7), 21);

    let mut total = 0;
    let mut add = |value| total += value;
    add(2);
    add(3);
    assert_eq!(total, 5);
}
```

## Practice

Build an owned String and move it into a closure that returns its length. Then attempt to use the original binding.

**Check your work.** The closure returns the length, and using the moved String causes a compiler error.

<details>
<summary>Hint</summary>

Write move followed by the empty closure parameter list.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/expressions/closure-expr.html)

[Previous lesson](069-operator-overloading.md) · [Study guide](../README.md) · [Next lesson](071-closure-traits.md)
