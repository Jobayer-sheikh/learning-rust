# Blocking coordination with barriers and condition variables

A barrier waits for a fixed number of arrivals. A condition variable waits for a predicate on mutex-protected state and releases the lock while waiting. Recheck the predicate when waking because wakeups can be spurious.

## Example

```rust
use std::{
    sync::{Condvar, Mutex},
    thread,
};

fn main() {
    let state = (Mutex::new(false), Condvar::new());
    thread::scope(|scope| {
        scope.spawn(|| {
            *state.0.lock().unwrap() = true;
            state.1.notify_one();
        });
        let guard = state
            .1
            .wait_while(state.0.lock().unwrap(), |ready| !*ready)
            .unwrap();
        assert!(*guard);
    });
}
```

## Practice

Change the predicate to wait for a counter to reach 2. Set it to 1 and then to 2 in the worker, notifying after each update.

**Check your work.** The waiting thread proceeds with a value of 2.

<details>
<summary>Hint</summary>

Use wait_while with a closure checking whether the counter is below 2.

</details>

[Rust documentation](https://doc.rust-lang.org/std/sync/struct.Condvar.html)

[Previous lesson](105-one-time-initialization.md) · [Study guide](../README.md) · [Next lesson](107-async-await.md)
