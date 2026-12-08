# Custom error types

An error enum can describe multiple failure cases. Implement Display for user-facing messages and Error so the type participates in standard error reporting. Use source to retain an underlying error when wrapping it.

## Example

```rust
use std::{error::Error, fmt};

#[derive(Debug)]
enum ScoreError {
    InvalidNumber,
}

impl fmt::Display for ScoreError {
    fn fmt(&self, formatter: &mut fmt::Formatter<'_>) -> fmt::Result {
        formatter.write_str("score must be a number")
    }
}

impl Error for ScoreError {}

fn score(text: &str) -> Result<u32, ScoreError> {
    text.parse().map_err(|_| ScoreError::InvalidNumber)
}

fn main() {
    assert_eq!(score("12").unwrap(), 12);
    assert_eq!(
        score("tea").unwrap_err().to_string(),
        "score must be a number"
    );
}
```

## Practice

Add a TooLarge variant and use it for numbers above 100.

**Check your work.** "101" and "tea" produce different errors.

<details>
<summary>Hint</summary>

Implement Display with a match and add an upper-limit branch after parsing.

</details>

[Rust documentation](https://doc.rust-lang.org/std/error/trait.Error.html)

[Previous lesson](042-question-mark.md) · [Study guide](../README.md) · [Next lesson](044-panics-and-never.md)
