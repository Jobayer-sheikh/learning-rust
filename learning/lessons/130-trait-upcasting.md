# Trait object upcasting

A trait object can coerce to an object of a supertrait. This makes it possible to pass a richer interface to code that requires only the base interface. Trait object upcasting stabilized in Rust 1.86.

## Example

```rust
trait Label {
    fn label(&self) -> &'static str;
}

trait Item: Label {
    fn priority(&self) -> u8;
}

struct Snack;

impl Label for Snack {
    fn label(&self) -> &'static str {
        "snack"
    }
}

impl Item for Snack {
    fn priority(&self) -> u8 {
        2
    }
}

fn main() {
    let item: &dyn Item = &Snack;
    let label: &dyn Label = item;
    assert_eq!(label.label(), "snack");
    assert_eq!(item.priority(), 2);
}
```

## Practice

Add a helper that accepts &dyn Label and call it with &dyn Item.

**Check your work.** The helper can call label, while priority remains accessible through &dyn Item.

<details>
<summary>Hint</summary>

Pass the richer reference directly where the helper expects the supertrait.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/type-coercions.html#unsized-coercions)

[Previous lesson](129-blanket-implementations.md) · [Study guide](../README.md) · [Next lesson](131-sized-types.md)
