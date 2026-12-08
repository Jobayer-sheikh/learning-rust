# Iterator adapters and consumers

Adapters such as map and filter are lazy. Consumers like sum and collect drive the iterator. Iter usually borrows elements, iter_mut borrows them mutably, and into_iter can consume an owned collection.

## Example

```rust
fn main() {
    let values = [1, 2, 3, 4];
    let doubled: Vec<_> = values
        .iter()
        .filter(|&&n| n % 2 == 0)
        .map(|n| n * 2)
        .collect();
    assert_eq!(doubled, [4, 8]);
    assert_eq!(values.len(), 4);
}
```

## Practice

Sum the squares of the even values in [1, 2, 3, 4, 5].

**Check your work.** The answer is 20.

<details>
<summary>Hint</summary>

Call filter, map, then sum::<i32>().

</details>

[Rust documentation](https://doc.rust-lang.org/std/iter/)

[Previous lesson](072-function-pointers.md) · [Study guide](../README.md) · [Next lesson](074-custom-iterators.md)
