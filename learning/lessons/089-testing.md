# Unit and integration tests

Unit tests commonly live near implementation code in a cfg(test) module. Integration test files in tests/ use the public library API from outside its crate. Run both through cargo test.

## Example

```rust
fn double(number: u32) -> u32 {
    number * 2
}

#[cfg(test)]
mod tests {
    use super::double;

    #[test]
    fn doubles_four() {
        assert_eq!(double(4), 8);
    }
}

fn main() {
    assert_eq!(double(4), 8);
}
```

## Practice

Add a unit test for zero. Then move double to src/lib.rs as pub and create tests/double.rs to test it externally.

**Check your work.** cargo test passes both checks. Integration code imports the package's library name.

<details>
<summary>Hint</summary>

Use #[test] on an ordinary function containing assert_eq!.

</details>

[Rust documentation](https://doc.rust-lang.org/book/ch11-03-test-organization.html)

[Previous lesson](088-build-scripts.md) · [Study guide](../README.md) · [Next lesson](090-rustdoc.md)
