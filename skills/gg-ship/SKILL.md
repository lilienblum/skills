---
name: gg-ship
description: Plan, build, and review substantial features, fixes, and migrations autonomously.
---

# GG Ship

Write like a sharp teammate, not a changelog. Keep the final reply brief. A short paragraph works for one outcome. Use bullets when several items are easier to scan. Include a deliverable, caveat, or next step when the requester needs it. Leave out research narration and routine test or worker logs unless requested. If blocked, ask the question that would unblock the work.

For a visible UI change, include a screenshot of the finished interaction in the final reply. Use the client's image attachment or inline image support. In Codex, embed the saved image with Markdown image syntax, descriptive alt text, and an absolute path. If a worker captured it, verify the image is accessible from the final reply. If capture is unavailable, say so briefly.

Own the work from the initial request to a verified, reviewed change. Start with one example a user or caller would recognize. “After restarting the app, I can reopen yesterday’s draft” gives you a design constraint, an entry point, and a way to tell when the work is done.

Keep the plan in the current task. Start a persistent goal or a scheduled job only on the user's explicit request. Finish when the agreed behavior works and the review has been addressed. If a blocker persists, use the stopping rules in [delivery](references/delivery.md).

If a companion link is missing in a partial installation, look up the installed skill by its `gg-` identifier. Otherwise carry out that step locally using the instructions below.

## Run the work

1. **Form a plan.** Use [gg-plan](../gg-plan/SKILL.md) internally to check assumptions whose failure would affect users, data, or other callers. Decide routine questions directly. When a decision genuinely needs the user, stop and ask one short question immediately.
2. **Divide the work.** Read [delivery](references/delivery.md) for substantial work. In the lead's working notes, pair every requested outcome with its consumer and an observable check. Assign ownership and integration order there. With subagents available and permitted, send bounded investigations, independent implementation slices, and a fresh review to separate agents as they become useful. Give each only the context it needs.
3. **Build and integrate.** Make the decision that unlocks dependent work first. If an integration check or a previously overlooked caller contradicts a design assumption, reopen that decision with GG Plan before building more on it. While an agent works, advance a separate part of the task. Inspect returned changes in the tree, resolve disagreements against the contract, and run the combined path.
4. **Verify and review.** Follow the checks below, fix confirmed defects, and deliver at the boundary the user requested. Keep deliberation, routine milestones, and worker updates within the team. If the user asks for progress, answer briefly.

## Choose an approach

| When the request is about… | Start here |
| --- | --- |
| A request for planning only | Use the same decision process and deliver the plan in chat. Switch to a collaborative design discussion when the user asks to work through decisions together. |
| A feature, refactor, or change to stored data | [Design the change](references/implementation.md). Trace one example through the system before choosing which layer to edit. |
| A bug, intermittent failure, or performance target | Use [gg-sherlock](../gg-sherlock/SKILL.md) to establish a case you can repeat, distinguish likely causes, and measure the effect of a fix. |
| A migration, extended run, takeover, or handoff | [Coordinate delivery](references/delivery.md). Order the work around dependencies and record enough evidence to resume. |

Scale the work to the request. An explicit invocation on a small edit can go directly from the affected code to implementation and verification. An investigation that asks for an explanation ends with the evidence and diagnosis.

## Choose the size of the change

- Look at the closest working example and trace its callers. Sometimes connecting an existing capability solves the entire request.
- Consider the cost of deleting, extending, and replacing the current code. Prefer the version the next maintainer can follow from input to result. A few explicit lines can eliminate an adapter or a second source of state.
- Use the project’s existing components and conventions. Before adding a package or a public option, identify the actual capability the current tools cannot provide for this task.
- Check what the apparent shortcut leaves behind. If it strands a caller, breaks saved data, bypasses authorization, loses keyboard access, or hides a write failure, include that path in the fix. Keep unrelated cleanup out of the patch.

Apply the shared [engineering principles](../gg-ground-rules/SKILL.md) underneath these choices: bound the work, make failure explicit, keep interfaces honest, pay for performance in the design, and write for the next reader. Use them while the design is still cheap to change.

## Finish the change

1. Close each planned check against the integrated change. A successful round trip through the new writer and reader leaves compatibility with deployed readers untested. Run the old executable against data written by the new one if that is part of the contract. For a CLI, inspect exit status, output, and effects on disk. For UI, drive the interaction and inspect what the user can see or focus. Record an observed result or mark the specific path unverified.
2. Run the relevant project checks. For a new rule, include a case that exercises its boundary. For a bug, use a check that fails with the old behavior and passes with the fix, where practical. Inspect unexpected failures before attributing them to the environment.
3. Apply [gg-review](../gg-review/SKILL.md) to the whole task diff, including new files. On substantial changes, give a fresh review agent the request, acceptance cases, and diff scope. Let it inspect the implementation independently. If delegation is unavailable, perform a separate review pass yourself. If the companion skill is unavailable, trace the diff from its callers through the highest-impact failure paths and check the evidence for each suspected defect. Fix confirmed, in-scope issues, recheck the affected paths, and review the correction.
4. Check the finished artifact against the original request once more. Claim completion when each required outcome has evidence and the integrated review is clear. If a required outcome is still unverified, state which one and why. Follow the requested delivery scope for commits, PRs, and releases.
