# Destructors and drop order

Drop customizes cleanup. Local variables in the same block normally drop in reverse declaration order. To destroy an owned value early, pass it to std::mem::drop.

## Example

```rust
use std::cell::RefCell;

struct Trace<'a>(&'static str, &'a RefCell<Vec<&'static str>>);

impl Drop for Trace<'_> {
    fn drop(&mut self) {
        self.1.borrow_mut().push(self.0);
    }
}

fn main() {
    let log = RefCell::new(Vec::new());
    {
        let _first = Trace("first", &log);
        let _second = Trace("second", &log);
    }
    assert_eq!(*log.borrow(), ["second", "first"]);
}
```

## Practice

Explicitly drop the first guard before the block ends.

**Check your work.** The log reads ["first", "second"].

<details>
<summary>Hint</summary>

Rename _first to first and call drop(first).

</details>

[Rust documentation](https://doc.rust-lang.org/reference/destructors.html)

[Previous lesson](029-borrowed-structs.md) · [Study guide](../README.md) · [Next lesson](031-structs.md)
