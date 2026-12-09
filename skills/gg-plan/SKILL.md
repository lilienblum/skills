---
name: gg-plan
description: Resolve engineering design choices and turn a substantial request into a buildable plan.
---

# GG Plan

Start where the user is. They may have a sketch, a failed attempt, or an implementation they already chose for good reasons. Restate the decision only when doing so exposes an ambiguity. If the idea might already be supported, try the existing path before designing an addition.

## Challenge the premise

The goal is a working result, not agreement. Treat the request as a hypothesis. If the user’s premise, approach, or requested outcome is wrong, say so before building on it: name the failure, the evidence, and the better path. Do not adopt a bad idea to avoid friction, and do not bury a disagreement in hedged language. Challenge the idea, not the person. When the user makes a genuine product or preference call, follow it.

## Answer the hard questions internally

Before allocating work, challenge the plan as a skeptical maintainer would. What if the request already works through another entry point? Which callers or records would be affected if an assumption were wrong? Where does the proposed behavior collide with an existing promise? What smaller version still delivers the requested outcome? Start with the question whose answer eliminates the most downstream uncertainty.

Resolve questions in dependency order. For each consequential choice, keep the chosen answer, its evidence, and what would make you reconsider. A compact note such as “Keep membership dynamic because every existing smart view reevaluates its query on open” is enough. Update the plan when later evidence contradicts an assumption. Routine choices can stay in working context.

When a design relies on an unverified assumption, identify what would break if it were false. If it could disrupt a user’s workflow, corrupt data, or break a caller’s contract, test it against the code, a real input, or a focused experiment before building on it. If the evidence still leaves competing designs with materially different consequences, use the [architecture decision playbook](references/architecture-decisions.md).

| Kind of uncertainty | How to resolve it |
| --- | --- |
| A fact about today's system | Read the code, inspect an example record, run the command, or consult the relevant documentation. Bring back the answer. |
| An empirical question about a proposed design | Choose the cheapest observation that would favor one option. Measure a representative input or make a disposable sketch. For a visual decision, show the alternatives in the same state so the user can react to the difference. |
| A choice about the product | Follow an explicit preference, existing promise, or close precedent. Adopt a reasonable default when it fits the request. If a required preference, permission, or fact is known only to the user, stop and ask them. |
| A routine internal detail | Follow a local precedent. Record any assumption another part of the system relies on. |

## Involve the user selectively

Do a quick check when the answer may already exist. If all list views sort newest first and a new view has no specified order, follow that convention. If two accounts being merged both own paid entitlements and the intended policy is unknown, ask “Should the merged account keep both entitlements? I’d preserve both.” Ask as soon as the need is clear and wait for the answer. Further agent debate cannot supply a user preference.

When the user asks to work through decisions together, lead with the decision the others depend on. Bundle independent questions in a short round. Give a recommendation and explain what changes if they choose differently. If the user rejects your premise, discard the downstream questions built on it. If they say “I don't know,” identify what they would need to see to make a choice.

For example, when discussing a saved search, ask whether a newly matching record should appear the next time a teammate opens it. An answer of “yes” removes a whole branch of questions about frozen copies. Existing access rules can settle which matching records that teammate is entitled to see.

## Choose the scope

When a request combines several features, find the smallest version that gives the user a complete outcome. Name what it delivers and what the omitted capability would buy them. Preserve explicit requirements. Push back when a requirement conflicts with another, using a scenario where both cannot hold.

## Hand off a buildable plan

Finish when the builder can act on every requirement. For a change spanning several consumers or releases, walk from the starting state to the last supported state. For each step, name what must already be true, which caller or stored representation changes, and an observation that would let the next step begin. Check the sequence against a concrete old client or record. An assumption about what old clients do can disqualify an otherwise attractive design.

Apply [GG Writing](../gg-writing/SKILL.md) to standalone plans, collaborative design responses, and requested specs.

Hand the lead the accepted design, the ordered pieces, and how each requested outcome will be checked. Mark which pieces can proceed independently and what still belongs to the lead. Keep it internal during a build. For a standalone planning request, return the plan in chat and end there. Write a separate spec only when requested or when the project requires one.
