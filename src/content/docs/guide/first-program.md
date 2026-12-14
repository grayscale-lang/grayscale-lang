---
title: "Your First Program"
prev:
  link: /grayscale-lang/overview/
  label: Overview
sidebar:
  order: 0
---

Every program's entry point is a function named `main`. Save this as `hello.gray`.

```gray
do main() {
    println("Hello, World!")
}
```

Each statement goes on its own line. To put two on one line, separate them with `;`.

## Running and building

```
gray hello.gray            Compile and run
gray build hello.gray      Compile to a native binary
gray build hello.gray -o hi   Choose the binary name
gray check hello.gray      Type check only
gray test                  Run every #test function
```
