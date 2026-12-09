---
name: gg-ground-rules
description: Base engineering guidelines for safety, performance, and maintainability, shared by GG Stack.
---

# GG Ground Rules

The base layer for GG Stack, adapted from [TigerBeetle's TigerStyle](https://tigerstyle.dev/) and [NASA's Power of Ten Rules](https://spinroot.com/gerard/pdf/P10.pdf). Apply them while writing and reviewing code, not after. Safety comes first, then performance, then the experience of the people who own the code.

Use [GG Writing](../gg-writing/SKILL.md) for documentation, review comments, and other collaborator-facing prose.

## Bound the work

Put a limit on everything: loops, queues, buffers, retries, concurrency, and time. Bound what a single request or tick can do. Prefer fixed intervals and batching over reacting to each external event; that keeps control flow yours and bounds latency and work per period. Avoid recursion and unbounded retries. When a loop cannot terminate by construction, assert that it cannot.

Preallocate or pool memory where it matters, and keep allocation out of request handling and hot paths. A known maximum makes memory predictable and avoids fragmentation and use-after-free.

## Make failure explicit

Handle every error. A swallowed failure turns a recoverable fault into corrupt state. Validate external input where it enters, then pass the validated value inward rather than repeating weaker checks in each caller.

Assert arguments, returns, preconditions, postconditions, and invariants: the state you expect and the state you do not. Assertions turn silent corruption into a loud crash, which is the only safe way to handle a violated invariant. Check the same property on both sides of a boundary (write and read, request and response), so a mistake on one path is caught by the other.

Use fixed-width types where the value has a defined width, and keep a check next to its use. The gap between where a value is checked and where it is used is where state bugs live.

## Keep the interface honest

Minimize the surface area of every module and function. Each public name is a contract and a maintenance cost. State the fault model: what can fail, how it surfaces, and what the caller must do.

Reduce dimensionality: a simpler signature means fewer branches at every call site, and those branches propagate through the call graph. Prefer a plain return value to a nullable one, and a nullable one to one that can also fail.

Push control flow up and data flow down. Let one function own the branching; keep helpers small and free of control flow. Give mutable state a single owner, and do not duplicate or alias it.

Add a dependency only when the current tools cannot provide the capability. Every one adds supply-chain, performance, and maintenance cost.

## Pay for performance in the design

When performance is part of the contract, sketch the load before choosing a design. Estimate network, storage, memory, and compute at both bandwidth and latency, weighted by how often each is used, then optimize the slowest resource first.

Batch to amortize fixed costs and separate the control plane (rare, assertion-heavy) from the data plane (hot, copy-free). Avoid copying and serializing in hot paths, and give the CPU large, predictable chunks of work.

## Write for the next reader

Names carry the design. Use full words, not abbreviations. Put units and qualifiers last (`latency_ms_max`), and give related names the same shape (`source`/`target`). Say why in comments and commits; the code says what, the reasoning says why.

## Prefer the smallest complete change

Solve the problem once, at the level where it belongs, rather than adding a layer that hides it. Do not leave speculative options, dead branches, or a known defect to fix later: code is easier to change while it is hot. Zero technical debt is what keeps progress real.
