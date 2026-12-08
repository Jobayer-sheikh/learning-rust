# Vectors

Vec<T> owns a growable contiguous buffer. Its length counts initialized elements and its capacity describes reserved space. Borrow it as a slice when the operation only needs existing elements.

## Example

```rust
fn main() {
    let mut scores = Vec::with_capacity(3);
    scores.extend([7, 9]);
    scores.push(11);
    assert_eq!(scores.get(1), Some(&9));
    assert_eq!(scores.len(), 3);
}
```

## Practice

Start with a vector of 1, 2, and 3. Remove 3, append 4, and sum the remaining values.

**Check your work.** The vector is [1, 2, 4] and the sum is 7.

<details>
<summary>Hint</summary>

Use pop, push, and iter().sum::<i32>().

</details>

[Rust documentation](https://doc.rust-lang.org/std/vec/struct.Vec.html)

[Previous lesson](044-panics-and-never.md) · [Study guide](../README.md) · [Next lesson](046-strings.md)
