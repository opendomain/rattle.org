---
layout: default
title: Join the Rattle open source community
---

# Help build the community around verified code

**Rattle** is a new systems programming language that Anthropic released as a research
preview. It reads like Rust, but where the type checker can't show your code is safe, you
supply a proof, and the compiler checks that proof all the way down to the x86 machine code
it emits.

rattle.org is starting an **open source foundation** for the people who want to learn it,
teach it, experiment with it and push its ideas forward. If verified software and AI-written
code interest you, we'd like you to be part of it.

<a class="cta" href="{{ '/join/' | relative_url }}">$ join --rattle-foundation</a>

---

## Why Rattle is worth your attention

- **Proofs instead of hope.** Functions carry `requires` and `ensures` contracts. The
  compiler turns them into proof obligations, and a build only succeeds when they hold.
- **Verified end to end.** The guarantees reach the executable's bytes, checked against a
  formal model of x86 processors and Linux processes.
- **Built for speed.** The goals are Rust-level expressiveness for kernels, drivers and
  runtimes, debug builds 10x faster than Rust, and a verified optimizing backend that is
  meant to compete with LLVM's O3.
- **Made for the AI era.** As AI models write more of the world's code, a machine-checked
  proof is a way to trust that code without reading every line.
  [Read why this matters &rarr;]({{ '/ai/' | relative_url }})

A small taste, adapted from the Rattle guide:

```rust
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

`#[total]` promises the function never panics and always returns; the `ensures` clause
says what it returns, and the build proves it. [More about the language &rarr;]({{ '/language/' | relative_url }})

---

## What the foundation will do

Anthropic published Rattle as a research preview. The upstream repository says it is
**not maintained and not accepting contributions**. That leaves room for a community
to grow around it, and that's the gap this foundation aims to fill:

1. **Learn together.** Tutorials, worked examples and study groups for Rattle and AnTT,
   its proof language. Proof assistants have a steep learning curve, and nobody should
   have to climb it alone.
2. **Document what we find.** Plain-language guides, FAQs and notes on the corners of
   the language, its build tooling and its known limitations.
3. **Build in the open.** Example programs, verified libraries and experiments, published
   under open licenses and built on the Apache-2.0 licensed release.
4. **Explore the open questions.** The Rattle README lists open problems: effects, FFI,
   more targets, package management, incremental adoption. Community research and
   prototypes can move them forward.
5. **Connect AI and verification.** We'll share workflows where AI models help write
   contracts and proofs, and look at what works and what doesn't.

---

## The book and the code

- [Proven Code: Learning Rattle and Formal Verification](https://opendomain.github.io/rattle-book/):
  a book in progress, free to read online for now.
- [Example code for the book](https://github.com/opendomain/rattle-book-code): public, under
  Apache 2.0. The Rust examples run; the Rattle code has not been compiled yet.
- [Rattle by Example](https://opendomain.github.io/rattle-by-example/): short runnable programs,
  one idea at a time. A book in progress; its Rattle code has not been compiled yet.

---

## Who should join

- Systems programmers curious about what comes after "memory safe"
- People who use proof assistants (Lean, Coq/Rocq, Agda, Isabelle) and want to apply
  them to real programs
- AI and ML engineers working on code generation, agents and evaluation
- Students, educators and researchers
- Anyone who wants to help organize, write, design or teach

No prior experience with formal verification is required.

<a class="cta" href="{{ '/join/' | relative_url }}">Get involved &rarr;</a>
