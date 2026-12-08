# If let and while let

If let runs a branch for a matching pattern and can add an else branch. While let repeats as long as the expression matches the pattern.

## Example

```rust
fn main() {
    let mut readings = vec![2, 4];
    if let Some(last) = readings.last() {
        assert_eq!(*last, 4);
    }
    let mut sum = 0;
    while let Some(value) = readings.pop() {
        sum += value;
    }
    assert_eq!(sum, 6);
}
```

## Practice

Pop all values in a vector and collect them in another vector using while let.

**Check your work.** [1, 2, 3] is collected as [3, 2, 1].

<details>
<summary>Hint</summary>

Vec::pop returns Option<T>.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/expressions/if-expr.html)

[Previous lesson](036-pattern-binding-modes.md) · [Study guide](../README.md) · [Next lesson](038-let-else.md)
