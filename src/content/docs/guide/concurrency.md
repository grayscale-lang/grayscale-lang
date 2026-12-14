---
title: "Concurrency"
sidebar:
  order: 14
---

Threading lives in four standard library modules: `threads`, `sync`, `channels` and `atomic`. They need POSIX threads. Calls into `threads` must sit inside an `unsafe` block or an `unsafe` function.

## Spawning threads

`threads.spawn` runs a function on a new thread and returns a handle. `threads.join` waits for it.

```gray
import @threads

do worker() {
    println("hello from a thread")
}

do main() {
    unsafe {
        mut handle = threads.spawn(()worker)
        threads.join(handle)
    }
}
```

`threads.spawn_arg` also passes one argument to the function. It can be of any type, as long as it matches the parameter exactly and holds no pointer or function value. Strings, arrays and maps are copied into the new thread.

```gray
import @threads

const Job struct {
    name string
    sizes [i64]
}

do run(job Job) {
    println("${job.name}: ${len(job.sizes)} items")
}

do main() {
    unsafe {
        mut handle = threads.spawn_arg(()run, Job{name: "resize", sizes: {64, 128}})
        threads.join(handle)
    }
}
```

## Sending messages with channels

A channel is a buffered queue. Channels carry `i64` values only.

```gray
import @channels

do main() {
    mut ch = channels.open(4)
    channels.send(ch, 10)
    channels.send(ch, 20)
    mut first = channels.receive(ch)
    mut second = channels.receive(ch)
    println(first + second)
    channels.close(ch)
}
```

A `Channel` has read-only `capacity`, `count` and `is_closed` members.

```gray
import @channels

do main() {
    mut ch = channels.open(4)
    channels.send(ch, 1)
    println("${ch.count} of ${ch.capacity}")
    println(ch)
}
```

## Protecting shared data with a mutex

```gray
import @sync

do main() {
    mut lock = sync.mutex()
    sync.lock(lock)
    println("inside the critical section")
    sync.unlock(lock)
    sync.destroy(lock)
}
```

## Atomic counters

`atomic` operates on `^i64` pointers without a lock. `add` returns the previous value.

```gray
import @atomic

do main() {
    mut counter i64 = 0
    mut previous = atomic.add(addr(counter), 5)
    println("${previous} -> ${atomic.load(addr(counter))}")
}
```
