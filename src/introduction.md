# Introduction

This book is meant to be a comprehensive guide to the Soma programming language, covering topics from `Hello, World!`s to compiler internals. It's intended to be a resource for both beginners and experienced programmers who want to learn about Soma and its features.

## Soma

Soma is a general-purpose dependently-typed functional programming language powered by Interaction Nets with a minimal runtime.

But wait, what does that even mean? Let's break it down:

### General-purpose

Soma is a language that is designed to be useful for a wide range of applications. Although dependent types and are often associated with proof assistants and theorem provers, Soma is intended to be a practical programming language that can be used for real-world applications.

### Dependently-typed

Dependent types are a powerful feature that allows types to depend on values.

This is great for low-level code and other safety-critical applications as it allows us to encode invariants in the type system and have the compiler check them at compile time. For example, we can define a type for vectors that includes the length of the vector as part of the type:

```soma
record String (len : Nat) where
    chars : Vec len Char

def first_element {n : Nat} (str : String (n+1)) : Char := ...
```

In the example above, we define a `String` type that includes the length of the string as part of the type. The `first_element` function takes a `String` of size `n+1`, which means that it can never be called with an empty string. If the length is *5*, `n` will be *4*. But if the length is 0, n will be -1, which is not a valid natural number.

That's just a simple example but it provides us with a small glimpse of the power of dependent types. Here is a more explicit example with stronger proofs:

```soma
def access_memory (address : Int32) (is_safe : address < 0x1000000) : Char := ...
```

Here, the function `access_memory` that takes an address and requires a proof that the address is less than `0x1000000`. This means that the function can only be called with safe addresses, and the compiler will check that the proof is valid at compile time.

### Functional Programming

Soma is a purely functional programming language, meaning it is heavily influenced by the λ-calculus. There is no mutability on the surface, no side effects, no statements. Instead, everything is an expression that evaluates to a value. This makes it easy to express mathematical concepts and reasoning that is very often poorly expressed in imperative languages, mainly because they are focused on **first-order logic** (reasoning about values) while functional languages are focused on **higher-order logic** (reasoning about functions), which is a strictly more powerful system but less [**decidable**](https://en.wikipedia.org/wiki/G%C3%B6del%27s_incompleteness_theorems#First_incompleteness_theorem).

For example, we can express complex categorical constructions like monads, functors, and applicatives in a very natural way. We can also express complex algorithms in a very concise and elegant way. For example:

```soma
def quicksort : List Nat -> List Nat
  | [] => []
  | (x:xs) =>
    let less := filter (λy -> y < x) xs in
    let greater := filter (λy -> y >= x) xs in
    quickSort less <> [x] <> quickSort greater
```

There you have it! quicksort in 6 lines of code. You've now tasted the irresistible elegance of functional programming.

For comparison, here is the same algorithm in Python:

```python
def partition(arr, low, high):
    pivot = arr[high]
    i = low - 1
    for j in range(low, high):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]
    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    return i + 1

def quick_sort(arr, low, high):
    if low < high:
        p = partition(arr, low, high)
        quick_sort(arr, low, p - 1)
        quick_sort(arr, p + 1, high)
```

But you may think "but Python's implementation is more efficient because it uses in-place sorting". This is not necessarily true because Soma's compiler aggressively optimizes code. In the quicksort example, Soma's compiler did:

1. Transformed [Scott-encoded lists](https://en.wikipedia.org/wiki/Mogensen%E2%80%93Scott_encoding#Lists) into flat-arrays and their acceses/clones into slices/views.
2. Transformed the recursive calls into loops and tail-recursive calls into jumps.
3. Fused the two `filter` calls into a single loop that partitions the array in-place.
4. Removed the intermediate lists and directly concatenated the results.
5. And more.

Soma's mission is to end the myth that functional programming is slow and inefficient.

### Interaction Nets

Interaction Nets are a computational model based on graph rewriting. They are a generalization of the λ-calculus and can be used to model any computation. They are particularly well-suited for modeling parallel computation since nodes can be rewritten independently of each other. This makes them a great fit for modern hardware architectures that are increasingly parallel.

There are many encodings of Interaction Nets, most notably **Interaction Combinators**, which is a minimalistic encoding that uses only three types of nodes. Soma uses a different encoding that is more efficient for our purposes, but the general idea is the same:

1. We represent our program as a graph of nodes and edges.
2. We define a set of rewrite rules that specify how the graph can be transformed.
3. We repeatedly apply the rewrite rules until we reach a normal form, which is the result

However, our runtime is not an interaction net interpreter, but rather a compiler that compiles our interaction net graph into efficient machine code. This allows us to achieve performance that is on par with low-level languages like C and Rust while still providing the benefits of a high-level functional programming language and automatic massive parallelism in whichever way the compiler and programmer see fit.

## Minimal Runtime

The runtime is about ~1,000 lines of heavily optimized Zig code, which is significantly smaller compared to other languages and adds very little overhead.

# Get started!

If you were intrigued by this short introduction and want to learn more about Soma, you can check out the [Getting Started](getting-started.md) chapter.