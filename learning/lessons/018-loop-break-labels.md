# Loop, break, and labels

A loop repeats until control exits. A labeled break can exit an outer loop, and break with a value can make a loop expression yield that value.

## Example

```rust
fn main() {
    let grid = [[1, 2], [3, 4]];
    let found = 'search: loop {
        for (row, values) in grid.iter().enumerate() {
            for (column, value) in values.iter().enumerate() {
                if *value == 3 {
                    break 'search Some((row, column));
                }
            }
        }
        break None;
    };
    assert_eq!(found, Some((1, 0)));
}
```

## Practice

Extract a search function with a target argument. Try a target that occurs in a later row and a missing target.

**Check your work.** 4 yields Some((1, 1)) and 9 yields None.

<details>
<summary>Hint</summary>

Keep the labeled break for a match and return None after scanning the whole grid.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/expressions/loop-expr.html)

[Previous lesson](017-if-else.md) · [Study guide](../README.md) · [Next lesson](019-while-for.md)
