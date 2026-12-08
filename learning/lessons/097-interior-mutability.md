# Cell and RefCell

Cell and RefCell provide single-threaded interior mutability through a shared reference. Cell moves, replaces, or copies values without handing out references. RefCell checks borrowing at runtime. Conflicting borrows panic unless you use try_borrow methods.

## Example

```rust
use std::cell::{Cell, RefCell};

fn main() {
    let count = Cell::new(1);
    count.set(count.get() + 1);
    let log = RefCell::new(vec!["start"]);
    log.borrow_mut().push("done");
    assert_eq!(count.get(), 2);
    assert_eq!(log.borrow().as_slice(), ["start", "done"]);
}
```

## Practice

Keep a shared RefCell borrow alive and verify that try_borrow_mut fails. Drop the borrow and try again.

**Check your work.** The second attempt succeeds.

<details>
<summary>Hint</summary>

Store the guard in a variable and pass it to drop when finished.

</details>

[Rust documentation](https://doc.rust-lang.org/std/cell/)

[Previous lesson](096-rc-and-weak.md) · [Study guide](../README.md) · [Next lesson](098-cow.md)
