---
name: gg-sherlock
description: Investigate and diagnose bugs, trace runtime behavior, and measure performance regressions.
---

# GG Sherlock

Start with the observation that would settle the question. When called by a builder or reviewer, return the shortest causal explanation plus a reproduction, source location, or measurement they can check. For a standalone diagnosis, preserve the working code and return the finding. Make a fix when the task includes implementation.

For a profile, trace, or performance regression, use the [performance playbook](references/performance.md) to attribute the cost and compare measurements.

## From symptom to cause

1. Capture the surprising result at the interface where it was reported. Include the initial state and the operation that triggers it. For a restart bug, persist real data and start a fresh process. For a visual glitch, observe the transition that glitches.
2. Find the earliest point where observed state diverges from expected state. If two causes fit, choose an observation that separates them. For example, if an import shows half the rows, count the parsed rows before changing either the parser or the renderer.
3. Vary one condition. Change input order, force a specific interleaving, interrupt one write, or compare versions as the evidence warrants. When a failure is intermittent, record the schedule or seed that triggered it. Remove instrumentation you added for diagnosis after it has served its purpose.
4. Identify the code responsible for the divergence and search other callers for the same assumption. For a requested fix, correct the cause, repeat the original case, and check a neighboring case that was working. Where practical, retain a check that can distinguish a fixed version from a broken one.

If reproduction requires hardware, permissions, or user data you cannot access, exercise the reachable part of the path. State which link in the explanation is still an inference. Request the smallest missing observation only if further local investigation cannot settle it. For a diagnosis-only request, return the causal chain and the evidence for it. Apply [GG Writing](../gg-writing/SKILL.md) to a standalone diagnosis while preserving that causal chain and any remaining inference.
