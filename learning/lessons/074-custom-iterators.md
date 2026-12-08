# Implementing Iterator and IntoIterator

Implement Iterator by defining Item and next. Implement IntoIterator to specify what iteration over a collection yields. Every Iterator already has an IntoIterator implementation that returns itself.

## Example

```rust
struct UpTo {
    next: u8,
    limit: u8,
}

impl Iterator for UpTo {
    type Item = u8;

    fn next(&mut self) -> Option<Self::Item> {
        if self.next >= self.limit {
            return None;
        }
        let value = self.next;
        self.next += 1;
        Some(value)
    }
}

fn main() {
    assert_eq!((UpTo { next: 0, limit: 3 }).collect::<Vec<_>>(), [0, 1, 2]);
}
```

## Practice

Create a Countdown type that yields 3, 2, and 1, then None.

**Check your work.** Collecting the countdown produces [3, 2, 1].

<details>
<summary>Hint</summary>

Return None at zero and decrement the stored value after saving an item.

</details>

[Rust documentation](https://doc.rust-lang.org/std/iter/trait.Iterator.html)

[Previous lesson](073-iterators.md) · [Study guide](../README.md) · [Next lesson](075-advanced-trait-bounds.md)
