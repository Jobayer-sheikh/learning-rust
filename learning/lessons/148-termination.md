# Exit codes and Termination

The return type of main must implement Termination. Common choices are (), Result, and ExitCode. Use ExitCode when the program needs explicit success or failure status. A Result uses its standard error-reporting behavior when main returns an error.

## Example

```rust
use std::process::ExitCode;

fn main() -> ExitCode {
    ExitCode::SUCCESS
}
```

## Practice

Change the program to return FAILURE on an argument named fail and run both paths.

**Check your work.** With fail the process exits nonzero. Without it the process succeeds.

<details>
<summary>Hint</summary>

Check args().nth(1).as_deref() against Some("fail").

</details>

[Rust documentation](https://doc.rust-lang.org/std/process/trait.Termination.html)

[Previous lesson](147-unsafe-cell.md) · [Study guide](../README.md) · [Next lesson](149-drop-guard.md)
