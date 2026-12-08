# Time and durations

Duration is an amount of time. Instant measures elapsed time with a monotonic clock. SystemTime represents wall-clock time and can move backward after clock adjustments.

## Example

```rust
use std::time::{Duration, Instant};

fn main() {
    let start = Instant::now();
    let timeout = Duration::from_millis(1500);
    assert_eq!(timeout.as_secs(), 1);
    println!("Elapsed: {:?}", start.elapsed());
}
```

## Practice

Combine 2 seconds and 750 milliseconds and print the total in milliseconds.

**Check your work.** The total is 2750.

<details>
<summary>Hint</summary>

Add two Duration values and use as_millis.

</details>

[Rust documentation](https://doc.rust-lang.org/std/time/)

[Previous lesson](055-cli-and-env.md) · [Study guide](../README.md) · [Next lesson](057-generics.md)
