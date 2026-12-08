# Structured cleanup with DropGuard

DropGuard stores a value and a cleanup function that runs when the guard is dropped. The API stabilized in Rust 1.100. It is useful when temporary resources need scoped cleanup without introducing a separate owner type.

## Example

```rust
use std::{cell::Cell, mem::DropGuard};

fn main() {
    let cleaned = Cell::new(false);
    {
        let _guard = DropGuard::new((), |_| cleaned.set(true));
        assert!(!cleaned.get());
    }
    assert!(cleaned.get());
}
```

## Practice

Create two guards around names and collect cleanup events into a shared RefCell. Let them leave scope together.

**Check your work.** The names are recorded in reverse declaration order.

<details>
<summary>Hint</summary>

Pass a closure to DropGuard::new that pushes the name into the log.

</details>

[Rust documentation](https://doc.rust-lang.org/std/mem/struct.DropGuard.html)

[Previous lesson](148-termination.md) · [Study guide](../README.md) · [Next lesson](150-nightly-feature-gates.md)
