---
name: gg-writing
description: Write and revise clear, specific, engaging prose for documentation, agent instructions, interface copy, plans, reviews, commits, comments, and handoffs. Use whenever producing or editing text for people or agents, including within other GG Stack skills. Avoid generic, inflated, formulaic AI-writing patterns while preserving the writer's voice; use situational humor where it suits the reader and stakes.
---

# GG Writing

Write for the reader and the occasion. Match the user's voice, the surrounding document, and the repository's conventions. A review finding, a release note, and a design proposal need different treatment.

Apply this guide to documentation, code comments, commit messages, review findings, PR replies, plans, interface copy, chat responses, and handbacks. Use it both for new writing and for editing existing prose.

Use the task-specific guides when they apply:

- [Technical documents](references/technical-documents.md): READMEs, guides, specs, runbooks, and reference material.
- [Agent-facing instructions](references/agent-facing.md): skills, `AGENTS.md`, `CLAUDE.md`, prompts, and other documents an agent follows.
- [Interface copy](references/interface-copy.md): labels, errors, empty states, confirmations, and localized strings.

The core patterns come partly from [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), a descriptive field guide rather than a style policy. The editing guidance also draws on [No AI Slop](https://github.com/petergyang/no-ai-slop). Repair weak substance and unsupported claims before polishing surface patterns. No word, punctuation mark, or sentence shape proves that text was AI-generated. Do not accuse people of using AI or revise to satisfy a detector.

## Start with something to say

Give the artifact one job. Name the actual reader and the action they should accomplish: configure, decide, diagnose, review, or hand off. Establish which facts support the writing and which concepts the reader already knows. Introduce a new concept or acronym before later text relies on it; do not spend paragraphs explaining prerequisites the audience already has.

Keep the details that distinguish this subject from any other. A concrete behavior, constraint, example, measurement, or disagreement gives the writing its substance. Do not invent claims, examples, statistics, or opinions to make a draft more interesting.

Read the full draft and its source material before editing. Notice the writer's vocabulary, cadence, bluntness, humor, uncertainty, and digressions. Make the minimum effective edit and leave strong, distinctive lines alone. When asked only to audit a draft, quote the relevant line, name the pattern, and suggest a fix without rewriting the piece or guessing its origin.

State uncertainty where it affects the reader. Name what was checked and what remains unknown. Do not fill a gap with speculation about what is "likely," claims that details are "not widely documented," or generic discussions of challenges and future prospects.

## Make the substance specific

- **Cut unearned importance.** Delete claims that a routine fact "marks a pivotal moment," "underscores its significance," "reflects a broader landscape," or forms an "enduring legacy" unless the text supplies evidence and the reader needs that context. Let the consequence carry the importance.
- **Replace vague associations with relationships.** Say who owns, causes, uses, reviewed, measured, or depends on what. "The worker is associated with billing" hides the useful fact; "the worker retries failed billing webhooks" supplies it.
- **Attribute precisely.** Replace "experts argue," "observers note," and "several sources" with the actual person, organization, or evidence. Do not turn one source into a consensus or attribute an inference to a source that did not make it.
- **Quantify when size matters.** Replace "significantly," "many," "often," "near-zero," and "sub-second" with a measurement when the claim depends on size or frequency. Narrow an unmeasured claim instead of inventing precision.
- **Earn the analysis.** An "-ing" tail such as "improving reliability, enhancing performance, and ensuring correctness" often adds a slogan after a fact. Explain the mechanism and evidence, or stop at the fact.
- **Omit boilerplate sections.** Do not add a formulaic conclusion, summary, awards section, or "challenges and future outlook" because the outline feels incomplete. End when the reader has the answer.

Inflated: "This pivotal cache improvement underscores our commitment to robust multi-tenant collaboration, enhancing trust across the evolving workspace landscape."

Useful: "Cache keys now include the workspace ID, so one workspace no longer receives another workspace's titles."

## Keep the sentences alive

Use direct subjects and verbs. Plain words such as "is," "are," and "has" are often more exact than "serves as," "functions as," "boasts," or "features."

Watch for dense clusters of stock language such as "delve," "pivotal," "testament," "landscape," "tapestry," "underscore," "highlight," "foster," "enhance," "vibrant," "robust," "meticulous," "leverage," and "multifaceted." Treat them as prompts to inspect the claim, not as banned words. Do not swap each one for a synonym and leave the empty sentence intact.

Use contrast when a real distinction exists. Repeated "not just X, but Y," "not X, but Y," and "Y rather than X" constructions make ordinary statements sound like revelations. The same applies to automatic trios of adjectives or consequences: include the items the subject needs, however many there are.

Cut faux-insight setups such as "what most people get wrong," dramatic colon reveals such as "The best part: it learns," rhetorical question-and-answer pairs, and final aphorisms that only imitate depth. State the claim directly and end on a concrete point or next action. Do not open a paragraph by recapping the previous one when the next fact can carry the transition.

Vary sentence length and structure to fit the thought. Combine dependent ideas that have been chopped into a string of dramatic fragments; keep a fragment that is clear and characteristic. Do not polish every sentence into the same tidy rhythm, insert mistakes to imitate a person, or avoid repeating a precise technical term. Follow the document's punctuation and capitalization conventions. Em dashes, curly quotes, bold text, lists, and emoji are choices with legitimate uses; none needs a blanket ban.

Read each sentence once at speech pace. If it needs a second pass to parse, name the subject, action, and consequence or split the two jobs it is trying to do. Do not shorten a clear, characteristic sentence merely to hit a word count.

Choose structure from the content: a short paragraph for one connected idea, bullets for distinct items, and headings only when they aid navigation. Do not turn every answer into bold-label bullets or decorative sections.

## Add humor when it fits

A dry aside, apt metaphor, or small callback can make technical writing easier to read. Draw the gag from a real detail: the retry loop that refuses to retire, the cache with a memory for the wrong workspace, the test that passes only when nobody is watching.

Keep humor occasional and proportional to the setting. One good aside is enough; a joke in every paragraph becomes another template. Skip it in urgent instructions, security or privacy warnings, incident communications, and other high-stakes bad news, even when a playful tone was requested elsewhere. Never make a contributor, user, or affected group the punchline. A review joke should not dilute a finding or embarrass its author.

The facts, reasoning, and next step must survive if the reader skips the joke. Avoid stock one-liners, forced memes, and jokes about being an AI. When the surrounding prose is formal or the user's preference is unknown, restraint is the better default.

## Leave chat and drafting artifacts out

Start with the answer or deliverable. Skip "Certainly," "You're absolutely right," "Here is a comprehensive breakdown," "I hope this helps," and automatic offers of more help. Courtesy is welcome when the conversation calls for it; canned customer-service filler is not.

Keep prompts, working notes, submission advice, and instructions to delete a section out of the finished artifact. Replace unresolved placeholders such as `[Your Name]`, `INSERT_SOURCE_URL`, and `2026-XX-XX`, unless the user explicitly requested a template. Do not present a template as finished work.

Report the actual change and its evidence. Claims to have "carefully reviewed," "ensured compliance," "improved clarity," or "preserved all details" add assurance without information. A useful handback names the changed behavior, the check that observed it, and any remaining gap.

Use the destination's native markup and heading conventions. Check that links, lists, code fences, and citation markers survived the move. Remove stray chatbot citation tokens and tracking parameters such as `utm_source=chatgpt.com`; preserve URL parameters that affect the resource.

## Make sources verifiable

A citation must exist and support the exact sentence attached to it. Check links, titles, authors, dates, DOIs, and ISBNs when they are used. Include a page or section when it helps the reader verify a book or long document. Do not invent a source, generalize from a plausible title, or cite a search result as though it were the underlying evidence.

For engineering prose, evidence may be a file and line, a reproduction, a measurement, or a command's observed result. Distinguish that evidence from an inference. If a claim cannot be verified, narrow the claim or label the unknown instead of decorating it with a citation.

## Revise in two passes

First check the substance: specific claims, exact relationships, supported attribution, and a clear answer for the reader. Then check the surface: stock phrasing, canned contrasts, forced trios, repetitive rhythm, excessive formatting, and leftover artifacts. Reversing that order can make weak content harder to spot.

Read the result once as the intended reader. Remove the opening if it only announces the topic, the ending if it only repeats the answer, and generic filler that adds no relevant information. A portable rule can still be essential; test whether it does work here, not whether it could appear elsewhere. Keep the details, rhythm, personal asides, and occasional oddity that make the writing belong to its author.
