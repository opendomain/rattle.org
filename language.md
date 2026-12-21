---
layout: default
title: The Rattle language
permalink: /language/
---

# The Rattle language

Rattle is a dependently typed, Rust-like language from Anthropic, published at
[github.com/anthropics/rattle](https://github.com/anthropics/rattle) as a research preview
under the Apache-2.0 license. This page summarizes the project's own documentation; the
repository is the authoritative source.

## Design goals

| Goal | What it means |
|---|---|
| **Correctness** | End-to-end verification of general-purpose programs, from source down to the executable running on an x86 processor. Memory-safe by default, able to scale up to full functional-correctness proofs of large systems, and explicit about what it assumes about its environment. |
| **Fast compilation** | A target of debug builds 10x faster than Rust, and under 100 ms from an edit to a binary in incremental mode. |
| **Fast binaries** | As expressive as Rust for low-level work like kernels, drivers, language runtimes and distributed systems, with a verified, self-hosted optimizing backend intended to compete with LLVM O3. |

## How it works

If you know Rust, much of Rattle will feel familiar: single ownership, `&` and `&mut`
borrows, structs, enums, traits, closures and `async`. The difference is what happens where
the type system alone can't show that code is safe.

- **Contracts.** A function states what it needs with `requires { ... }` and what it
  guarantees with `ensures { ... }`. Callers must prove the preconditions; nothing is
  checked at run time.
- **Proofs in AnTT.** Contracts and proofs are written in **AnTT**, a dependent type theory
  and proof assistant in the same family as Lean and Agda. The compiler generates the goals,
  and tactics such as `grind_qf` handle routine arithmetic and equalities.
- **Operators that need proofs.** Arithmetic must not overflow, divisors must be nonzero,
  array indices must be in bounds and casts must fit. Wrapping or NaN-producing behaviour
  is available when you ask for it explicitly.
- **Totality levels.** Attributes describe how a function may behave: `#[never_panics]`
  means it won't panic, `#[total]` means it won't panic and will terminate, and
  `#[unconfined]` allows IO.
- **Linear types by default.** Values must be used exactly once unless the type opts into
  `Drop` or `Copy`, so resources can't be silently leaked.
- **Verified concurrency.** `Mutex<T, Leveled>` proves deadlock freedom with lock levels.
- **An easy on-ramp.** A Rust dialect mode lets you start without contracts. Safety is
  still proven, but the program may panic instead of carrying proofs.

### Under the hood

- Rattle's intermediate representation (MIR) has formal semantics, and contracts become
  proof obligations over it.
- Each backend that lowers MIR to x86-64 Linux executables must prove it preserves the
  program's meaning.
- The compiler is bootstrapped directly from AnTT.

## What's in the repository

| Folder | Contents |
|---|---|
| `rattle/` | The language: compiler, program logic, standard library and examples |
| `antt/` | AnTT, the dependent type theory and proof assistant |
| `x86-model/` | A formal model of x86 processors and Linux processes, in Lean and AnTT |
| `skills/` | Skills for working on Rattle with an AI model |

## Demos from the release

- A verified compiler from a small expression language to x86 executables
- A verified zlib implementation that, in preliminary benchmarks, decompresses about 1.5x
  as fast as libdeflate
- A verified ray tracer
- AnTT libraries covering nearly all of Mathlib (over 230,000 theorems)
- An x86 model that boots Linux from reset to a shell and runs programs like GCC, Python
  and nginx

## Know the limits

Rattle is a research preview, and the project is upfront about that:

- It is **not security audited** and should not be used in production or to verify
  untrusted or malicious code.
- AnTT and Rattle have known holes, and the surface-language frontend is trusted rather
  than verified.
- Proofs end at a tested (not proved) model of x86 and Linux.
- Only x86-64 Linux is supported today, the build uses Bazel, and there is no package
  registry.

The repository's `rattle/docs/THREAT_MODEL.md` describes the trusted base in detail.

## Start reading

- [Rattle README](https://github.com/anthropics/rattle#readme)
- [Guide to writing Rattle programs](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md)
- [Threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md)
- [AnTT primer](https://github.com/anthropics/rattle/blob/main/antt/docs/primer.md)
- [Building the compiler from source](https://github.com/anthropics/rattle/blob/main/rattle/README.md#building-from-source)
