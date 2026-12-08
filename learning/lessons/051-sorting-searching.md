# Sorting and searching slices

Sort a slice before calling binary_search with the same ordering. Stable sort preserves the order of equal elements. Binary search reports the insertion position for a missing item.

## Example

```rust
fn main() {
    let mut data = [9, 2, 5];
    data.sort();
    assert_eq!(data, [2, 5, 9]);
    assert_eq!(data.binary_search(&9), Ok(2));
}
```

## Practice

Sort [9, 2, 5], then search for 5 and 4.

**Check your work.** The results are Ok(1) and Err(1).

<details>
<summary>Hint</summary>

Use sort followed by binary_search(&value).

</details>

[Rust documentation](https://doc.rust-lang.org/std/primitive.slice.html)

[Previous lesson](050-queues-and-heaps.md) · [Study guide](../README.md) · [Next lesson](052-paths.md)
