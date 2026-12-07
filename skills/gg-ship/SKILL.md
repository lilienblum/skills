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
2. **Divide the work.** Read [delivery](references/delivery.md) for substantial work. In the lead's working notes, pair every requested outcome with its consumer and an observable check. Assign ownership and integration order there. With subagents available and permitted, send bounded investigations and a fresh review to separate agents as they become useful.
3. **Build and integrate.** Hand the agreed contract, accepted approach, and acceptance checks to [GG Execute](../gg-execute/SKILL.md), which sizes the change and carries the implementation and verification loop. Keep ownership of sequencing and release boundaries: make the decision that unlocks dependent work first, advance a separate part of the task while a worker builds, and run the combined path. If an integration check or a previously overlooked caller contradicts a design assumption, reopen that decision with GG Plan before building more on it.
4. **Verify and deliver.** Confirm that GG Execute’s evidence covers each requested outcome, apply [gg-review](../gg-review/SKILL.md) to the whole diff when a fresh review is still needed, and deliver at the boundary the user requested. Keep deliberation, routine milestones, and worker updates within the team.

## Choose an approach

| When the request is about… | Start here |
| --- | --- |
| A request for planning only | Use the same decision process and deliver the plan in chat. Switch to a collaborative design discussion when the user asks to work through decisions together. |
| A feature, refactor, or change to stored data | Hand it to [GG Execute](../gg-execute/SKILL.md). Trace one example through the system before choosing which layer to edit. |
| A bug, intermittent failure, or performance target | Use [gg-sherlock](../gg-sherlock/SKILL.md) to establish a case you can repeat, distinguish likely causes, and measure the effect of a fix. |
| A migration, extended run, takeover, or handoff | [Coordinate delivery](references/delivery.md). Order the work around dependencies and record enough evidence to resume. |

Scale the work to the request. An explicit invocation on a small edit can go directly from the affected code to implementation and verification. An investigation that asks for an explanation ends with the evidence and diagnosis.

## Finish and deliver

1. Check the finished artifact against the original request once more. Each required outcome needs evidence; if one is still unverified, state which and why. On substantial changes, give a fresh review agent the request, acceptance cases, and diff scope and let it inspect the implementation independently; if delegation is unavailable, perform a separate review pass yourself. Fix confirmed, in-scope issues and recheck the affected paths.
2. Follow the requested delivery scope for commits, PRs, and releases. Inspect exactly what will be included and keep unrelated user changes out. Use the stopping rules in [delivery](references/delivery.md) when a blocker persists.
