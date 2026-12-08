# Project 1 · Temperature converter

Build a program that accepts a numeric argument and a conversion direction. Practice functions, argument handling, pattern matching, and recoverable errors. [Functions](../lessons/013-functions.md) · [Arguments](../lessons/055-cli-and-env.md) · [Match](../lessons/034-match.md) · [Result](../lessons/041-result.md)

## Build it

1. Implement two functions for Celsius and Fahrenheit. The forward formula is `celsius * 9.0 / 5.0 + 32.0`. Rearrange it for the reverse conversion.
2. Read a mode from the first program argument and a temperature from the second. Accept `c-to-f` and `f-to-c` and use `parse::<f64>()` for the input.
3. Print a result with two decimal places. For invalid input or a missing argument, print a short usage message and exit with a nonzero status. Treat non-finite inputs as invalid.
4. Add tests for the conversion functions and test the command itself with the cases below.

## Check your work

| Command | Expected result |
| --- | --- |
| `cargo run -- c-to-f 0` | `32.00 F` |
| `cargo run -- c-to-f 100` | `212.00 F` |
| `cargo run -- f-to-c 32` | `0.00 C` |
| `cargo run -- c-to-f -40` | `-40.00 F` |
| `cargo run -- f-to-c nope` | Error and nonzero exit |
| `cargo run --` | Usage and nonzero exit |

[Study guide](../README.md) · [Next project](02-word-frequency.md)
