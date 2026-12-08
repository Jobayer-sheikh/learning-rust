# Macro hygiene and expansion

Declarative macros have mixed-site hygiene. A local binding introduced in the expansion has its own identity. Use $crate to refer to items in the defining crate from an exported macro. Evaluate expression arguments once when repeated evaluation would surprise callers.

## Example

```rust
macro_rules! doubled {
    ($value:expr) => {{
        let temporary = $value;
        temporary + temporary
    }};
}

fn main() {
    let temporary = 5;
    assert_eq!(doubled!(temporary + 1), 12);
    assert_eq!(temporary, 5);
}
```

## Practice

Change an argument to increment a counter and verify the counter changes only once each time the macro runs.

**Check your work.** Calling the macro with a block that increments from 0 to 1 returns 2 and leaves counter at 1.

<details>
<summary>Hint</summary>

Keep the temporary binding inside the macro's block.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/macros-by-example.html#hygiene)

[Previous lesson](082-declarative-macros.md) · [Study guide](../README.md) · [Next lesson](084-procedural-macros.md)
