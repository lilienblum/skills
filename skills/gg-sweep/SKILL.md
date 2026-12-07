---
name: gg-sweep
description: Review a codebase, pull request, or local changes and fix confirmed defects.
---

# GG Sweep

Review the target, apply confirmed fixes, and verify the result. Invoking this skill authorizes local code and test edits. Keep findings internal as you work. Go straight from a confirmed defect to its correction.

## Set the target

| Request | Review boundary |
| --- | --- |
| “Sweep my changes” or a bare invocation | Inventory staged, unstaged, and relevant untracked files. Review the combined change and its effects on existing callers. With a clean tree, report that briefly and stop. |
| “Sweep this PR” or a named branch | Identify the actual head and target and review their merge-base diff. Apply fixes in a checkout of the reviewed head. Use an isolated worktree if switching would disturb local work. |
| “Sweep the codebase” or a named subsystem | Inventory the app's entry points, modules, stores, and background jobs. Track which areas have been inspected. Include existing defects in scope, even on a clean tree. Divide a large target by behavior and keep one writer per area. |

Carry forward the target already established in the conversation. Use a narrower path, commit range, or subsystem when the user supplies one.

For a large sweep, delegate independent read-only reviews when available. Give each reviewer a bounded area and its callers. Reconcile findings at shared interfaces before assigning repairs. Track coverage internally so that the first serious finding does not end the sweep early.

## Review, repair, verify

1. Use [GG Review](../gg-review/SKILL.md) to trace the target's behavior, including invariants and state transitions. Record each candidate's trigger, consequence, and source location. Check existing guards and caller contracts. If the user supplied review comments, confirm each against the current code.
2. Apply [GG Ship](../gg-ship/SKILL.md)'s implementation and verification guidance to confirmed findings, highest impact first. Fix shared causes once. Preserve unrelated edits and the user's staging choices. Use existing behavior and project conventions to settle routine decisions. If a correction depends on a genuinely unknown product rule, leave that item open, finish independent fixes, and identify the missing decision in the result.
3. Reproduce each defect where practical, add a focused regression check when existing coverage misses it, and run the affected project checks. Inspect the integrated diff against the original scope. For substantial repairs, use a fresh reviewer when available. Fix regressions introduced by the repairs and recheck the affected paths. End when the target has been covered and confirmed fixes are verified, or when a remaining issue has a concrete blocker.

Write like a sharp teammate, not a changelog. Keep the reply brief. Summarize related fixes together and use bullets for distinct issues when helpful. If the review found no actionable issues, say so. Disclose unresolved defects, material coverage gaps, or failed checks. Leave fixes in the working tree unless the user also requested a commit, push, or PR action.
