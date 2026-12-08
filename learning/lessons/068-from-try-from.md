# Conversions with From and TryFrom

From expresses an infallible conversion and supplies Into automatically. TryFrom represents conversions that may fail and supplies TryInto. Prefer implementing From or TryFrom on your own types rather than implementing their reverse traits directly.

## Example

```rust
#[derive(Debug, PartialEq, Eq)]
struct Count(u32);

impl From<u16> for Count {
    fn from(value: u16) -> Self {
        Self(u32::from(value))
    }
}

fn main() {
    let count: Count = 4_u16.into();
    assert_eq!(count, Count(4));
}
```

## Practice

Add a fallible conversion from u16 to Percent that accepts 0 through 100.

**Check your work.** Percent::try_from(100) succeeds and Percent::try_from(101) fails.

<details>
<summary>Hint</summary>

Implement TryFrom<u16> with an associated Error type and a range check.

</details>

[Rust documentation](https://doc.rust-lang.org/std/convert/)

[Previous lesson](067-derive.md) · [Study guide](../README.md) · [Next lesson](069-operator-overloading.md)
