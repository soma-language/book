# Introduction

This book is meant to be a comprehensive guide to the Soma programming language, covering topics from `Hello, World!`s to compiler internals. It's intended to be a resource for both beginners and experienced programmers who want to learn about Soma and its features.

## Soma

Soma is a general-purpose dependently-typed functional programming language powered by Interaction Nets with a minimal runtime.

### General Purpose

Soma is a language that is designed to be useful for a wide range of applications. Although dependent types and are often associated with proof assistants and theorem provers, Soma is intended to be a practical programming language that can be used for real-world applications.

### Dependently-Typed

Dependent types are a powerful feature that allows types to depend on values.

This is great for low-level code and other safety-critical applications as it allows us to encode invariants in the type system and have the compiler check them for us. For example, we can define a `Packet` type that has a `payload_size` parameter that specifies the size of the payload buffer:

```soma
record Buffer (n : Nat) where
  data: Array Byte n

record Packet (payload_size : Nat) where
  header : Buffer 4,
  payload : Buffer payload_size,
  checksum : Buffer 2

def readPacket (n : Nat) (file : File) : IO (Packet n) := compose
  bind header <- read_exact 4 file
  bind payload <- read_exact n file
  bind checksum <- read_exact 2 file
  pure (Packet::New header payload checksum)
```

Now this `readPacket` function will only compile if the caller provides a `payload_size` that matches the actual size of the payload buffer. This can help prevent buffer overflows and other memory safety issues.

### Functional Programming

Soma is a functional programming language, which means that functions are first-class citizens and can be passed around as values. This allows for a more declarative style of programming and can lead to more concise and expressive code:

```soma
def quicksort : List Nat -> List Nat
  | [] => []
  | (x:xs) =>
    let less := filter (λy -> y < x) xs in
    let greater := filter (λy -> y >= x) xs in
    quickSort less <> [x] <> quickSort greater
```

There you have it! quicksort in 6 lines of code. This is just a simple example, but it demonstrates how functional programming can lead to more concise and expressive code.
