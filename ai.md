---
layout: default
title: Why Rattle matters for AI
permalink: /ai/
---

# Why Rattle matters for AI

AI models now write a large and growing share of new code. That raises a simple question
with no easy answer: **how do you trust code that no human wrote, and that no human may
ever fully read?**

Tests catch some bugs. Code review catches others. Neither scales to millions of lines a
day produced by machines. Rattle is built around a different answer: make the code carry
a **machine-checked proof** that it does what it claims.

## The problem: more code, less review

- AI coding tools make producing code cheap, so the bottleneck moves to **checking** it.
- Generated code can look right while hiding subtle errors: an off-by-one index, an
  integer overflow, a missed edge case, a race condition.
- In systems software (kernels, drivers, compression, networking) those subtle errors
  become crashes and security vulnerabilities.

## The idea: let the proof do the reviewing

In Rattle, a function's contract says what it requires and what it guarantees. The
compiler won't produce a binary until every obligation is proven, and the proofs are
checked all the way down to x86 machine code.

That changes what a human has to review:

| Without verification | With Rattle |
|---|---|
| Read the whole implementation and hope you spot the bug | Read the **contract**: the short statement of what the code promises |
| Trust that the tests cover the important cases | The proof covers **every** input |
| Trust that the compiler didn't introduce a bug | The backend itself is **proven** to preserve meaning |

An AI model can write a fast, low-level implementation, and the checker, not the model,
decides whether it is correct. A wrong proof simply doesn't compile.

## Smarter models, stronger guarantees

Writing proofs has historically been slow, expert work, which is a big reason formal
verification stayed niche. Rattle's README describes a design meant to scale as models get
more capable, with smarter models helping to mechanize the proofs. The project's
reasoning is that formal verification becomes critical
"when LLMs write most code."

That creates a virtuous loop:

1. **Models write code and proofs.** The tedious part of verification is exactly the kind
   of structured, checkable work that AI is good at drafting.
2. **The checker is the referee.** A proof is either accepted or rejected, which gives
   models clear, automatic feedback with no human grading needed.
3. **Humans focus on intent.** People spend their time on what the software *should* do,
   written as readable contracts.

The repository even ships with agent skills and project instructions for working on it
with an AI model, a sign that this workflow is part of the design from day one.

## Evidence that it's real

The release isn't only a proposal. It includes a verified zlib, a verified ray tracer, a
verified compiler for a small language, and AnTT translations of nearly all of Mathlib.
These are the kinds of large, practical artifacts that AI-assisted proving makes
feasible.

## Where the community comes in

Verified, AI-written software is a new way of working, and much of it is still being
figured out:

- Which prompting and agent workflows produce proofs most reliably?
- How do we write contracts that people can actually read and review?
- How can existing Rust code adopt verification a piece at a time?
- What benchmarks tell us how well models are doing at verification?

These are the questions the rattle.org foundation wants to work on together, in the open.

<a class="cta" href="{{ '/join/' | relative_url }}">Help answer them &rarr;</a>
