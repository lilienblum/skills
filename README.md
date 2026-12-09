# GG Stack

[![skills.sh](https://skills.sh/b/lilienblum/skills)](https://skills.sh/lilienblum/skills)

Agent skills for shipping and sweeping code. Each one does the annoying part and shows its receipts.

- **GG Ship** — takes a feature from idea to tested, reviewed code. You set the outcome; it picks the approach, tests its assumptions, and only interrupts for the product calls that are actually yours.
- **GG Sweep** — point it at a branch, PR, or whole codebase. It reviews, fixes what it can prove is broken, and checks the patch before you can say “LGTM.”
- **GG Execute** — does the hands-on work: turns an agreed change into a verified patch, then shows the checks it ran.
- **GG Plan** — thinks the design through before anyone writes code, so the flaw shows up before review does.
- **GG Sherlock** — follows the bug until it confesses. Evidence, not vibes.
- **GG Review** — review findings only. No edits, no “while I was in there.”
- **GG PR Babysit** — stays on the PR through CI, conflicts, and comments until it’s actually mergeable.
- **GG Ground Rules** — safety first, then performance, then maintainability. The boring stuff that keeps the rest honest.
- **GG Writing** — shared prose guidance: concrete details, natural sentences, no chatbot filler, and room for a well-timed gag.

## How GG Stack earns trust

It earns trust the way a staff engineer does: by looking for the reason its work might be wrong.

- It tests the assumptions that could hurt users, data, or another system before committing to a design.
- Then it tries to break that design: the caller it missed, the old writer, the request that arrives mid-migration.
- It proves the change works on the real path — old data, old clients, the combined system — then gets a fresh review and fixes what the evidence confirms.
- It makes the routine calls itself. Only when multiple outcomes are defensible does it ask one short question and wait.

## Give it a try

Run this from your project folder:

```sh
npx skills add lilienblum/skills --skill '*'
```

Then pick a skill in any coding agent that supports Agent Skills — and point it at something that’s been bothering you.

## License

MIT License
