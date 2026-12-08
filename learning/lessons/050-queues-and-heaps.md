# Queues and heaps

VecDeque supports efficient additions and removals at both ends. BinaryHeap yields its largest element first by default. Wrap elements in Reverse for smallest-first ordering.

## Example

```rust
use std::collections::{BinaryHeap, VecDeque};

fn main() {
    let mut queue = VecDeque::from([8, 2, 5]);
    let mut heap = BinaryHeap::from([8, 2, 5]);
    assert_eq!(queue.pop_front(), Some(8));
    assert_eq!(heap.pop(), Some(8));
    assert_eq!(heap.pop(), Some(5));
}
```

## Practice

Process the values 8, 2, and 5 in arrival order and then in ascending priority order.

**Check your work.** The two sequences are [8, 2, 5] and [2, 5, 8].

<details>
<summary>Hint</summary>

Use pop_front on a deque and push Reverse(value) into a heap.

</details>

[Rust documentation](https://doc.rust-lang.org/std/collections/)

[Previous lesson](049-btree-collections.md) · [Study guide](../README.md) · [Next lesson](051-sorting-searching.md)
