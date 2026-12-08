# Panics and the never type

A panic signals that execution cannot continue normally. Build configuration can choose unwinding or aborting. A function returning the never type ! never returns normally, so its call can appear where another type is expected.

## Example

```rust
fn invalid() -> ! {
    panic!("expected 0 through 100");
}

fn percent(value: u8) -> u8 {
    if value <= 100 { value } else { invalid() }
}

fn main() {
    assert_eq!(percent(60), 60);
}
```

## Practice

Temporarily call percent(101) and read the panic. Then implement try_percent returning a Result for user-supplied input.

**Check your work.** The revised API returns Err for 101 and Ok(100) for 100.

<details>
<summary>Hint</summary>

Use a guard and an explanatory error value.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/types/never.html)

[Previous lesson](043-custom-errors.md) · [Study guide](../README.md) · [Next lesson](045-vectors.md)
