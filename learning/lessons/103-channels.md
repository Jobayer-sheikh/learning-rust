# Channels and message passing

A multi-producer, single-consumer channel sends owned messages. Cloning the sender permits more producers. The receiver finishes iteration once all senders drop and pending messages have been consumed.

## Example

```rust
use std::{sync::mpsc, thread};

fn main() {
    let (sender, receiver) = mpsc::channel();
    let worker = thread::spawn(move || sender.send(String::from("ready")).unwrap());
    assert_eq!(receiver.recv().unwrap(), "ready");
    worker.join().unwrap();
}
```

## Practice

Start two threads sending 5 and 8, then sum values from the receiver iterator.

**Check your work.** The sum is 13 regardless of arrival order.

<details>
<summary>Hint</summary>

Move a sender into each worker and make sure no original sender remains alive during iteration.

</details>

[Rust documentation](https://doc.rust-lang.org/std/sync/mpsc/)

[Previous lesson](102-locks.md) · [Study guide](../README.md) · [Next lesson](104-atomics.md)
