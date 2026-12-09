---
name: gg-pr-babysit
description: Drive one or more pull requests through merge conflicts, CI, and review comments until they are ready to merge.
---

# GG PR Babysit

Own each target PR until nothing remains for the author or a contributor to do. The PR may belong to the user, a teammate, or anyone else; a link, number, branch, or description is enough to start.

Never merge, close, or approve a PR, and never dismiss a review, unless the user explicitly asks for that specific PR. Pushing fixes, resolving conflicts, and replying on threads are in scope. If the user asks only for status, inspect and report without pushing.

Apply [GG Writing](../gg-writing/SKILL.md) to PR comments, review replies, and status reports.

## Establish the targets

- Resolve the link, number, branch, or PR mentioned in the request. For a stack, order the PRs from the base upward by their base and head chain. For several unrelated PRs, keep a status per PR.
- Read the current picture before editing: head and base revisions, mergeability, required checks and their status, review decision, open and resolved threads, and any bot or agent comment that announces work in progress.
- A placeholder comment, a pending status card, or a check that has not started means a review or action is still processing. Treat that as pending, not clear, and come back after it finishes.
- Use the host's CLI (`gh`, `glab`, or the API) when available. Otherwise work from the remote refs and the page the user linked.

## Work the queues

1. **Conflicts and base drift.** Fetch the latest base. Resolve conflicts in the PR branch using the repository's convention: merge the base in, or rebase and force-push when the project rebases. Rerun the affected checks either way. In a stack, rebase bottom-up and update the dependent PRs. Do not rewrite a branch someone else is actively working on without saying so first.
2. **CI and actions.** Separate queued and in-progress from failed. Retry only with a concrete reason, such as an infrastructure failure or an expired runner; fix real failures instead. If a required check never starts, report the permission or configuration cause rather than waiting on it.
3. **Comments and reviews.** Read every thread at the current revision, including resolved ones that a later commit may have invalidated. Confirm each finding against the current code, using [GG Review](../gg-review/SKILL.md) when the thread is substantial. Fix it with [GG Execute](../gg-execute/SKILL.md), then reply with what changed and where. Do not resolve a thread you did not address. When a comment needs a product decision, stop and ask the shortest question that unblocks it.
4. **In-flight and stale state.** A review that predates the latest push does not clear the PR. Re-check pending reviews, bot results, approval counts, and newly required checks after every push. Re-read the conversation in case someone replied while you worked.

## Wait without spinning

- Re-check every 15 minutes, not in a tight loop. Spend the interval on another queue or another target.
- Watch with that cadence and a one-hour cap: `gh pr checks <pr> --watch --interval 900`, `gh run watch <run> --interval 900` under a timeout, or the platform equivalent. Re-inventory when it returns.
- A pending review or bot with no completion signal gets the same 15-minute cadence, for up to an hour. If it has not settled by then, report the pending item and stop; continue only if the user asks to keep watching.
- Do not hold a session open for a long CI run or keep re-polling an unchanged state.
- Schedule a recurring check only when the user asks for one.

## Know when to stop

Finish a PR when all required checks have settled, no conflict remains, no actionable thread is open, and no review or bot is still processing. Report it as ready to merge, never as merged.

A PR is also done for this skill when the only remaining action belongs to someone else: a required human approval, a permission the author lacks, a repository setting, or a decision only the user can make. Name the person or setting and the exact action.

If repeated checks show the same state and no action is available, report what is being waited on rather than continuing to poll.

Keep the final report per PR: state, commits pushed, checks, open threads, and the next action with its owner.
