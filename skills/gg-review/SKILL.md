---
name: gg-review
description: Review code and pull requests, or audit app invariants and implicit state machines.
---

# GG Review

Review the change the author is proposing. Reconstruct the promised behavior from the request, issue, or PR description. A good finding lets the author reproduce a consequence or follow a short, decisive path through the code.

## Establish the scope

- **Local changes.** Use `git status --short` to inventory the tree. Inspect the index, the unstaged diff, and relevant untracked files. A new caller or fixture can explain a change that looks wrong in isolation. Respect a request to review only one file, commit, or part of the tree.
- **Branch or PR.** Identify its actual target and head. Compare against the merge base, then inspect surrounding definitions and consumers at the reviewed revision. In a stack, use the stated parent branch. Use CI results and previous comments as leads. Check which revision they refer to.
- **Code supplied in chat.** Work from the snippet or patch and the contracts provided. If a conclusion requires a missing caller or deployment setting, say exactly what would settle it.
- **App-wide audit.** When asked to inventory invariants or implicit state machines, start from the app's entry points, stores, and background jobs. Return the inventory for the inspected scope, including guarantees that hold, then flag reachable violations. Identify any paths you could not inspect. An audit can surface existing defects without a diff.

Group the diff by behavior. When a change touches a relied-on guarantee or an entity's lifecycle, or the user requests an audit of either, use the [invariants and transitions playbook](references/invariants-and-transitions.md). Review tests alongside their production paths. In a large diff, separate generated or mechanical edits from changes to decisions, data, and side effects. Account for both.

## Investigate a suspected defect

1. Walk a concrete input through the code. Include the event order if retries, concurrent requests, cleanup, or background work matter. For a patch, compare the same path in the base version to see what the change introduces or exposes.
2. Try to disprove the concern. Look for an earlier guard, a database constraint, an actual caller, an ownership boundary, or a test that exercises that exact case. Use [the review cases](references/review-cases.md) for checks that fit this diff.
3. Run a small, non-destructive reproduction when it will distinguish two readings. For a disputed runtime or performance claim, give [gg-sherlock](../gg-sherlock/SKILL.md) the exact hypothesis and reviewed revision. If that skill is unavailable, compare the same input on the base and the proposed version yourself. A clear code path can establish a defect on its own. A passing suite establishes only what its tests exercise.
4. Keep a finding when you can explain who is affected, under what conditions, and how the diff causes the outcome. Treat several symptoms of one faulty decision as one finding. Raise a missing test when you can identify the behavior that could break unnoticed.

Judge design-level defects against the shared [engineering principles](../gg-ground-rules/SKILL.md). An unbounded loop, an unhandled error, a missing invariant assertion, or an unnecessary copy in a hot path is a finding when you can name the input or load that turns it into a failure. Cite the principle, not a personal preference. In a partial installation where that skill is missing, apply the same four checks from these examples.

## Deliver the review

Apply [GG Writing](../gg-writing/SKILL.md) when writing findings and PR review text. Its prose heuristics are not code-review findings; review prose quality only when it is in scope.

Lead with the issue that most affects the decision to merge. Use one compact bullet per distinct defect. Attach a file and line at the reviewed revision, give the trigger and consequence, then suggest a correction when clear. For example, “Reusing this exporter for a second workspace returns the first workspace’s titles. Include the workspace in the cache key.” Use severity labels if they aid triage or the repository requires them.

Separate confirmed findings from questions whose answers would change the verdict. If there are no actionable findings, say so and name any unverified path that could materially change that assessment. Omit praise, style nits, and a file-by-file retelling.

For repeat reviews, check the latest diff, verify previous findings against the current code, and inspect changes made to address them. A standalone review returns findings in chat. Under GG Ship, GG Sweep, or GG PR Babysit, return confirmed findings to GG Execute. Post a PR review or edit the working tree when the user asks for that action.
