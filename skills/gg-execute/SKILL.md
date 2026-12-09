---
name: gg-execute
description: Implement an agreed change and verify it end to end.
---

# GG Execute

Do the hands-on work a lead has already scoped: turn an agreed change into a verified patch. Invoking this skill authorizes local code and test edits. Keep findings internal; go from a confirmed requirement to its implementation and check.

You may be called by GG Ship, GG Sweep, or GG PR Babysit. Take the contract you were handed: the requested outcome, the accepted approach, and the checks that define done. If the assignment is only a vague request, establish the smallest usable contract before editing. Ask one short question when the outcome genuinely belongs to the user.

If a companion link is missing in a partial installation, look up the installed skill by its `gg-` identifier. Otherwise carry out that step locally using the instructions below.

## Choose the size of the change

- Look at the closest working example and trace its callers. Sometimes connecting an existing capability solves the entire request.
- Consider the cost of deleting, extending, and replacing the current code. Prefer the version the next maintainer can follow from input to result. A few explicit lines can eliminate an adapter or a second source of state.
- Use the project’s existing components and conventions. Before adding a package or a public option, identify the actual capability the current tools cannot provide for this task.
- Check what the apparent shortcut leaves behind. If it strands a caller, breaks saved data, bypasses authorization, loses keyboard access, or hides a write failure, include that path in the fix. Keep unrelated cleanup out of the patch.

Apply the shared [engineering principles](../gg-ground-rules/SKILL.md) while the design is still cheap to change: bound the work, make failure explicit, keep interfaces honest, pay for performance in the design, and write for the next reader.

## Build the change

Trace one example through the system before choosing which layer to edit, then use [design the change](references/implementation.md) for the technique that fits the task: new behavior, refactoring, stored data, repeated edits, or visual changes.

1. **Make the unlocking decision first.** Start with the interface or assumption other pieces depend on. If an integration check contradicts a design assumption, fix that decision before building more on it.
2. **Work in verifiable slices.** Pair each requested outcome with its consumer and an observable check. Keep coupled edits together when separating them would leave a broken intermediate state.
3. **Delegate independent slices when permitted.** Give a worker the agreed contract, the files it owns, an acceptance example, and the integration boundary, and keep the central path yourself. Inspect returned changes in the tree, resolve disagreements against the contract, and run the combined path. With no helpers, keep the same separation between building, testing, and review in one session.
4. **Integrate and clean up.** Read the change from the first caller to the final side effect. Remove speculative flags, abandoned experiments, dead compatibility branches, and boilerplate you introduced. Preserve unrelated work already in the tree.

## Verify before handing back

1. Close each planned check against the integrated change. A successful round trip through the new writer and reader leaves compatibility with deployed readers untested; run the old executable against data written by the new one when that is part of the contract. For a CLI, inspect exit status, output, and effects on disk. For UI, drive the interaction and inspect what the user can see or focus. Record an observed result or mark the specific path unverified.
2. Run the relevant project checks. For a new rule, include a case that exercises its boundary. For a bug, use a check that fails with the old behavior and passes with the fix, where practical. Inspect unexpected failures before attributing them to the environment.
3. Apply [GG Review](../gg-review/SKILL.md) to the whole change, including new files. On substantial work, give a fresh reviewer the request, acceptance cases, and diff scope. If delegation is unavailable, perform a separate review pass yourself. Fix confirmed, in-scope issues, recheck the affected paths, and review the correction.
4. Check the finished artifact against the original contract once more. Hand back when each required outcome has evidence; otherwise state which outcome is unverified and why.

## Hand back

Apply [GG Writing](../gg-writing/SKILL.md) to documentation and comments you add or edit, commit or PR text, and the handback itself.

Report the changed paths, the checks you actually ran with their observed results, any product decision left open, and any path you could not verify. Keep test logs and research narration out unless they are the evidence. Leave the change in the working tree unless the caller asked for a commit, push, or PR. If the same failure recurs with no new observation, stop and report the gap rather than looping.
