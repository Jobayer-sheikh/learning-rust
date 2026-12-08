# Traits and default methods

A trait defines an interface. A type implements it with impl Trait for Type. Default methods can call required methods, and implementations can override those defaults.

## Example

```rust
trait Named {
    fn name(&self) -> &str;

    fn description(&self) -> String {
        format!("Item: {}", self.name())
    }
}

struct Snack(&'static str);

impl Named for Snack {
    fn name(&self) -> &str {
        self.0
    }
}

fn main() {
    assert_eq!(Snack("plum").description(), "Item: plum");
}
```

## Practice

Create a Drink type implementing Named and give it a custom description.

**Check your work.** A drink named tea describes itself as Drink: tea.

<details>
<summary>Hint</summary>

Implement name and override description.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/traits.html)

[Previous lesson](057-generics.md) · [Study guide](../README.md) · [Next lesson](059-trait-bounds.md)
