# Mutex and RwLock

A Mutex permits one lock holder at a time. An RwLock permits multiple readers or one writer. A guard releases its lock when dropped. Standard locks can report poisoning after a panic under conditions documented by the type.

## Example

```rust
use std::sync::{Mutex, RwLock};

fn main() {
    let total = Mutex::new(0);
    *total.lock().unwrap() += 2;
    assert_eq!(*total.lock().unwrap(), 2);

    let label = RwLock::new(String::from("old"));
    *label.write().unwrap() = String::from("new");
    assert_eq!(*label.read().unwrap(), "new");
}
```

## Practice

Use a scoped thread to write a value behind an RwLock. Join it and read the updated value.

**Check your work.** The value starts at 0 and ends at 8.

<details>
<summary>Hint</summary>

Use write().unwrap() to mutate and read().unwrap() to inspect.

</details>

[Rust documentation](https://doc.rust-lang.org/std/sync/)

[Previous lesson](101-arc.md) · [Study guide](../README.md) · [Next lesson](103-channels.md)
