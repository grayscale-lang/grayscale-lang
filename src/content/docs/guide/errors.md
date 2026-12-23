---
title: "Handling Errors"
sidebar:
  order: 10
---

A function that can fail returns a tuple whose last element is `Error`. Success is `nil`.

```gray
do divide(a f64, b f64) -> (f64, Error) {
    if b == 0.0 {
        return 0.0, error(.InvalidInput, "division by zero")
    }
    return a / b, nil
}

do main() {
    mut result, err = divide(10.0, 4.0)
    if err != nil {
        eprintln("Error: ${err}")
        exit(1)
    }
    println(result)
}
```

The first argument to `error()` identifies what went wrong. Choose a [builtin error code](/grayscale-lang/language/error-handling/#builtin-error-codes) or [define your own with `#error_code`](#your-own-error-codes).

You must destructure the result. Assigning a fallible call to a single variable is a compile error. To discard the error on purpose, bind it to `_`.

An `Error` can be printed and interpolated as a whole, which shows both fields. A `nil` `Error` prints as `nil`. Use `err.msg` when you want the message alone. Both fields can be assigned, and copies of an `Error` refer to the same error.

```gray
do main() {
    mut err = error(.NotFound, "no such file")
    println(err)
    println(err.msg)
}
```

## Which error was it

`err.code` is an `ErrorCode`. Compare it directly or use `when`, which needs a `default` branch here.

```gray
do find(id i64) -> (string, Error) {
    if id != 1 {
        return "", error(.NotFound, "no such user")
    }
    return "alice", nil
}

do main() {
    mut name, err = find(2)
    when err.code {
        is .NotFound { println("not found") }
        default { println(err.msg) }
    }
    println(name)
}
```

## Passing errors up with `or_return`

`or_return` returns from the enclosing function when the call fails, giving zero values for the other slots and the original error.

```gray
import @io

do first_line(file_path string) -> (string, Error) {
    mut content = io.read_file(file_path) or_return
    return content, nil
}

do main() {
    mut line, err = first_line("notes.txt")
    if err != nil {
        println("could not read: ${err}")
        exit(1)
    }
    println(line)
}
```

## Aborting with `or_panic`

`or_panic` aborts the program when the call fails. It panics with the error's message, or with the string written after it. Unlike `or_return`, it is legal in `main()` and in functions that return no `Error`.

```gray
import @strconv

do main() {
    mut port = strconv.to_i64("8080") or_panic
    mut retries = strconv.to_i64("3") or_panic "retries must be a number"
    println(port + retries)
}
```

## Falling back with `or_default`

`or_default` substitutes fallback values when the call fails. The error is discarded, and the fallbacks are used one per value the call returns, in return order. On success the fallbacks are not evaluated.

```gray
import @strconv

do main() {
    mut port = strconv.to_i64("not a number") or_default 8080
    println(port)
}
```

`or_default` needs a binding, so a bare `call() or_default 0` is an error. To inspect the error instead, destructure it: `mut value, err = call()`.

## Your own error codes

Mark a plain enum with `#error_code` and its variants join `ErrorCode`.

```gray
#error_code
const PaymentErrors enum {
    PAYMENT_DECLINED
    PAYMENT_EXPIRED
}

do charge(amount i64) -> Error {
    if amount > 100 {
        return error(.PAYMENT_DECLINED, "over the limit")
    }
    return nil
}

do main() {
    mut err = charge(500)
    if err != nil {
        println("${err.code}: ${err.msg}")
    }
}
```

## Cleaning up with `ensure`

`ensure` runs a call when the function exits, on every path. `defer` is another spelling of the same keyword; use one or the other within a file. A runtime panic, including a failed `assert`, does not run pending `defer`/`ensure` calls. A test that fails by `assert`, panic, or `exit` is abandoned at that point, and its pending `defer`/`ensure` calls do not run. In a `server` handler or middleware, a panic ends only that request.

```gray
do cleanup() {
    println("cleaning up")
}

do work(fail bool) {
    ensure cleanup()
    if fail {
        return
    }
    println("finished")
}

do main() {
    work(true)
    work(false)
}
```
