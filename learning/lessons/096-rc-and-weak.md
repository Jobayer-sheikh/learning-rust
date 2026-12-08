# Rc and Weak

Rc<T> gives single-threaded shared ownership. Cloning Rc increments the strong count and shares the allocation. A Weak pointer observes the value without keeping it alive. Upgrade returns None once the last owner drops.

## Example

```rust
use std::rc::Rc;

fn main() {
    let owner = Rc::new(String::from("shared"));
    let observer = Rc::downgrade(&owner);
    assert!(observer.upgrade().is_some());
    drop(owner);
    assert!(observer.upgrade().is_none());
}
```

## Practice

Create a second strong owner, drop the first, and check the weak pointer. Then drop the second.

**Check your work.** Upgrade succeeds until the last strong owner drops.

<details>
<summary>Hint</summary>

Use Rc::clone and drop on the two owners.

</details>

[Rust documentation](https://doc.rust-lang.org/std/rc/)

[Previous lesson](095-deref.md) · [Study guide](../README.md) · [Next lesson](097-interior-mutability.md)
