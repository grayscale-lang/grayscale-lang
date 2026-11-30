---
title: "Testing"
sidebar:
  order: 15
---

Mark a top-level function with `#test` and run it with `gray test`. Test functions take no parameters, return nothing, and are stripped from normal builds.

```gray
do add(a i64, b i64) -> i64 {
    return a + b
}

#test
do test_add() {
    assert(add(2, 3) == 5)
    assert(add(-1, 1) == 0)
}

do main() {
    println(add(1, 2))
}
```

```
gray test                Run every #test function under the current directory
gray test file.gray      Run the tests in one file
gray test ./src/...      Run the tests in every file under a directory
gray test --filter add   Run only the tests whose name contains "add"
```

A failed `assert`, any runtime panic, or a call to `exit` inside a test is recorded as a failure and the runner moves on to the next test. A failed `assert` or panic on a spawned thread fails the running test while the test function keeps running, but `exit` from a spawned thread ends the test binary. `gray test` exits non-zero if any test fails.

`--filter` matches function names and is case-sensitive. If no test matches in any file, `gray test` exits non-zero. `-define:NAME=VALUE` overrides a `#define` constant in the tests.
