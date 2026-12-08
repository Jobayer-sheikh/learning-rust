# Floating-point types

`f32` and `f64` store binary floating-point values. Some decimal fractions round when converted or calculated. Compare results with a tolerance appropriate for the operation.

## Example

```rust
fn main() {
    let total = 0.1_f64 + 0.2;
    assert!((total - 0.3).abs() < 1e-12);
    assert!(f64::NAN.is_nan());
}
```

## Practice

Implement a Celsius-to-Fahrenheit converter returning f64.

**Check your work.** 0.0 and 100.0 convert to approximately 32.0 and 212.0.

<details>
<summary>Hint</summary>

Use celsius * 9.0 / 5.0 + 32.0 and compare absolute errors.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/types/numeric.html)

[Previous lesson](007-integers.md) · [Study guide](../README.md) · [Next lesson](009-booleans.md)
