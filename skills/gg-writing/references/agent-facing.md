# Agent-facing instructions

Use this guide for skills, `AGENTS.md`, `CLAUDE.md`, prompts, and other documents an agent follows. It draws on [Writing for Agents](https://github.com/mattpocock/skills/blob/HEAD/skills/productivity/writing-for-agents/SKILL.md).

## Make pointers trigger reliably

A skill description or document pointer spends attention every time it enters context. Lead with the task and name the distinct cases that should load the material. Do not pad it with synonyms for the same case or repeat identity the body already supplies.

A pointer must say what the target contains and when to read it. "Use the migration playbook for stored-data changes and compatibility checks" gives the agent a branch; "See the helpful migration document" leaves a guessing game.

## Put information at the right level

Inline what every path needs. Put branch-specific detail behind an explicit pointer so the main procedure stays visible. Keep each concept's definition, rules, and caveats together rather than scattering them across the document.

Do not disclose so much that the agent cannot find a required rule. If every run needs a completion criterion or safety constraint, keep it beside the step it governs.

Use a compact, established term when it carries the intended behavior. Repeat that term instead of paraphrasing the concept three ways. Define a coined term before relying on it.

## Make completion observable

Give each procedure a completion criterion the agent can check. "Every modified caller is accounted for" demands more legwork than "review the callers." "Each requested outcome has an observed result or a named gap" is clearer than "verify thoroughly."

Phrase the target behavior positively. "Write one-line comments that explain why" directs attention better than a pile of prohibited comment shapes. Keep a necessary prohibition paired with the action that replaces it.

## Prune and test

Keep each meaning in one authoritative place. Duplication increases maintenance and can make a minor rule seem more important than the central procedure. Link to the owner instead.

Treat the environment as a source of truth. Do not restate a script name, configuration value, or directory listing the agent can inspect cheaply. Document the unwritten convention, rationale, or trap that inspection cannot reveal.

Prune instructions that do not change the agent's default behavior, but keep safety, truth, and contractual invariants explicit even when the current model usually obeys them. Those rules define the obligation rather than merely steering a preference. For other instructions whose usefulness is uncertain, run a representative task and inspect the path the agent actually took. Keep the rule that changes a wrong decision; remove the one that merely sounds responsible.
