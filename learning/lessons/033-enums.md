# Enums and discriminants

An enum chooses one of several variants. Variants can carry tuple-like or named fields or be fieldless. Fieldless enums can name explicit numeric discriminants.

## Example

```rust
enum Action {
    Reset,
    Add(i32),
}

fn change(action: Action) -> i32 {
    match action {
        Action::Reset => 0,
        Action::Add(amount) => amount,
    }
}

fn main() {
    assert_eq!(change(Action::Reset), 0);
    assert_eq!(change(Action::Add(3)), 3);
}
```

## Practice

Add a Move variant carrying x and y, then update the match to handle it.

**Check your work.** A Move with coordinates (2, 3) yields 5 under your new match arm.

<details>
<summary>Hint</summary>

Use Move { x: i32, y: i32 } and bind both fields in the arm.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/enumerations.html)

[Previous lesson](032-methods.md) · [Study guide](../README.md) · [Next lesson](034-match.md)
