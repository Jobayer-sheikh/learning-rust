# Generic associated types

A generic associated type can take parameters of its own, including a lifetime tied to the receiver. This is useful for interfaces that lend a result borrowing from the caller's receiver.

## Example

```rust
trait Lend {
    type View<'a>
    where
        Self: 'a;

    fn lend(&self) -> Self::View<'_>;
}

impl Lend for String {
    type View<'a> = &'a str;

    fn lend(&self) -> Self::View<'_> {
        self.as_str()
    }
}

fn main() {
    let text = String::from("rust");
    assert_eq!(text.lend(), "rust");
}
```

## Practice

Implement Lend for Vec<u8> so it yields a borrowed byte slice.

**Check your work.** For [3, 7], lend returns &[3, 7].

<details>
<summary>Hint</summary>

Set View<'a> to &'a [u8] and preserve the required where Self: 'a bound.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/associated-items.html#associated-types)

[Previous lesson](060-associated-types.md) · [Study guide](../README.md) · [Next lesson](062-const-generics.md)
