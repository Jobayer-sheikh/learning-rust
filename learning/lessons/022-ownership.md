# Ownership and moves

A non-Copy value normally moves when passed by value or assigned to a new binding. After the move, use the new owner. The original binding can be used again after reinitialization.

## Example

```rust
fn rename(mut name: String) -> String {
    name.push_str(" Jr.");
    name
}

fn main() {
    let name = String::from("Ferris");
    let renamed = rename(name);
    assert_eq!(renamed, "Ferris Jr.");
}
```

## Practice

Try using name after the call to rename. Read the compiler error and then revise the call so both names are usable.

**Check your work.** The original is Ferris and the result is Ferris Jr.

<details>
<summary>Hint</summary>

Pass name.clone() to give the function a distinct owned string.

</details>

[Rust documentation](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html)

[Previous lesson](021-formatting.md) · [Study guide](../README.md) · [Next lesson](023-copy-clone.md)
