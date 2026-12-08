# While, for, and continue

A while loop checks its condition before every iteration. A for loop asks an IntoIterator value for its items. Continue skips to the next iteration.

## Example

```rust
fn main() {
    let mut remaining = 3;
    while remaining > 0 {
        remaining -= 1;
    }
    let mut sum = 0;
    for number in 1..=5 {
        if number % 2 == 0 {
            continue;
        }
        sum += number;
    }
    assert_eq!((remaining, sum), (0, 9));
}
```

## Practice

Sum even integers from 1 through 10 with for, then repeat with while.

**Check your work.** Both sums equal 30.

<details>
<summary>Hint</summary>

Make sure the while counter advances even when skipping an odd number.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/expressions/loop-expr.html)

[Previous lesson](018-loop-break-labels.md) · [Study guide](../README.md) · [Next lesson](020-type-inference-and-coercion.md)
