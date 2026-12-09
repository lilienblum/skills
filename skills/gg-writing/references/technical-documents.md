# Technical documents

Use this guide for READMEs, tutorials, how-to guides, specs, design documents, runbooks, postmortems, changelogs, and reference material. It draws on [Vercel's writing guidelines](https://github.com/vercel-labs/writing-guidelines), [Writing Shape](https://github.com/mattpocock/skills/blob/HEAD/skills/in-progress/writing-shape/SKILL.md), [Writing Beats](https://github.com/mattpocock/skills/blob/HEAD/skills/in-progress/writing-beats/SKILL.md), and [Technical Writing](https://github.com/riekelt/technical-writer).

## Set the document's contract

Before a new document or substantial section, record in working notes:

```text
Kind: <normative|descriptive|historical|runbook|reference>
Audience: <the actual reader>
Purpose: <what the reader must accomplish>
Non-goals: <what this document deliberately leaves out>
```

Use the request, sources, and nearby documents to fill these fields. Make a safe assumption when it will not materially change the result. Ask when an unknown would change the audience, substance, or scope. Keep the checkpoint out of the finished document unless its schema requires it.

Read one or two comparable documents nearby and adopt their conventions. Check whether the topic already has an owner; extending it usually beats creating a rival document. If an index or README lists sibling documents, add the new one.

Classify before editing because truth works differently across document kinds:

| Kind | Edit rule |
| --- | --- |
| Normative: contracts, principles, style guides | Do not weaken the contract to match code that violates it. Record the discrepancy. |
| Descriptive: component docs, flows, state machines | Match current, verified implementation behavior. |
| Historical: changelogs, old decisions, applied migrations | Preserve accepted history. Correct it with a new dated entry. |
| Runbook: operations and troubleshooting | Use steps that have been exercised against the real path. Mark any step not verified. |
| Reference: APIs, configuration, flags, file formats | Cover the agreed surface exhaustively, including defaults and constraints. |

## Build a path for the reader

Give the page a reader-shaped title and one job. A tutorial, a troubleshooting guide, and an API reference can link to each other without trying to occupy the same page.

Let the opening establish the question, outcome, or promise. Each following block should make one move the reader needs next: ground a concept, supply an example, explain a decision, or complete an action. If a later block needs an unfamiliar concept, introduce it first. Define an acronym at first use unless the audience already owns it.

Check each block by asking what would break if it disappeared. Cut it when the answer is nothing. Keep source material that does not fit out of the document; finishing the reader's journey matters more than emptying the research pile.

Match tone to the task:

- **Tutorial:** warm, predictable, and explicit about prerequisites.
- **How-to:** terse steps for someone already mid-task.
- **Reference:** neutral, precise, exhaustive, and easy to quote.
- **Conceptual explanation:** examples and analogies that help the reader explain the idea to someone else.
- **Troubleshooting:** acknowledge the observed problem, then move to diagnosis or repair without an apology routine.
- **Proposal:** the decision, alternatives, costs, risks, and evidence the reader needs to judge it.

## Make instructions usable

Address the reader as `you` and use imperative steps: "Run the migration," "Click **Save**." Prefer present tense and active voice when the actor matters. Passive voice is acceptable when the actor is unknown or irrelevant.

Use numbered lists for sequences and bullets for genuinely parallel items. Use prose for an argument whose parts are not parallel. Keep a paragraph on one idea; split it when it tries to do two jobs, not because it crossed an arbitrary sentence count.

Use descriptive headings that reveal the section's content. Avoid a generic "Overview" or "Caveats" when "Prerequisites for self-hosting" or "Caveats when using shared caches" tells the reader more.

Replace "easy," "simple," "quick," and "just" with the actual effort, conditions, or limitation when they minimize the reader's task.

Tag code fences with a language and explain what the example demonstrates. Run an example before presenting it as runnable. Keep only the lines needed for the current lesson and use project conventions for placeholders. Make link text name its destination rather than "click here" or a bare "learn more."

## Preserve truth and ownership

For descriptive and operational documents, state current, verified behavior and cite the source of consequential claims. Historical documents instead record verified behavior at the relevant time. Documents add reasoning, constraints, invariants, and alternatives; avoid restating what the code already makes obvious.

Keep one authoritative home for each fact and link to it. A summary routes the reader; it does not create a second version that can drift. Quote when the original wording matters, otherwise paraphrase and preserve the source's meaning.

Edit surgically. Preserve the host document's voice, structure, numbering, identifiers, and deliberate detours unless they obstruct the task. Do not rewrite accepted history or turn a normative rule into a description of noncompliant code.
