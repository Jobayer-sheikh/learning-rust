# Declarative macros

Macro_rules matches token patterns and expands tokens. Fragment kinds such as expr identify expected syntax. Repetitions use forms such as $($item:expr),* and should include an optional trailing separator when appropriate.

## Example

```rust
macro_rules! sum {
    ($first:expr $(, $rest:expr)*) => {
        $first $(+ $rest)*
    };
}

fn main() {
    assert_eq!(sum!(1, 2, 3), 6);
}
```

## Practice

Add an optional trailing comma and support summing zero expressions.

**Check your work.** sum!(3, 4,) yields 7 and sum!() yields 0.

<details>
<summary>Hint</summary>

Use $(,)? after the repetition and start the expansion from the literal 0.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/macros-by-example.html)

[Previous lesson](081-conditional-compilation.md) · [Study guide](../README.md) · [Next lesson](083-macro-hygiene.md)
