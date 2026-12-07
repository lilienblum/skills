# Coordinate delivery

## Sequence a larger change

Work backward from a verifiable end state. Identify the decision or interface that other work depends on, then divide the implementation into pieces with an observable result. “Old and new records both load” is a useful checkpoint. “Finish the persistence layer” gives the next person little to verify.

For each piece, identify prerequisites, shared files or state, and the check that allows the next piece to begin. Keep coupled edits together when separating them creates a broken intermediate state. For a migration, keep a short inventory of consumers still on the old path and cross them off using a search or an executable check.

## Keep the lead's context useful

Use subagents for work whose detailed exploration can stay outside the main conversation. Pick roles according to the task.

| Assignment | What to send | What to get back |
| --- | --- | --- |
| Investigate an unfamiliar subsystem or test an assumption a caller relies on | One question, relevant entry points, constraints, and what would break if the assumption were wrong | A conclusion, source locations or observations, and any evidence against the conclusion |
| Implement an independent piece | The agreed contract, owned files or subsystem, acceptance example, and integration boundary | Changed paths, actual checks and results, and any decision that affects another piece |
| Review the integrated change | The user's request, actual diff scope, acceptance examples, and review instructions | Findings with triggers and locations, plus any material verification gap |

Give a worker a fresh context and the smallest sufficient brief when the environment supports it. Keep large traces, exploratory reads, and failed experiments in the worker's context. Ask for the decisive observation and where to inspect the underlying artifact. Share changes to a contract with affected workers before they build on an obsolete assumption.

Keep one owner for a shared schema or tightly coupled files. Parallelize across disjoint changes, or pair a read-only investigation with implementation elsewhere. The lead can implement the central path while helpers handle bounded pieces. Read the returned diffs and exercise the combined behavior. If agents are unavailable, keep the same separation between building, testing, and review in one session.

**Recover a stalled assignment.** Inspect the worker's status and actual diff. A quiet worker making progress can continue. If it has failed or is blocked on information the lead already has, supply that information or reclaim the slice. Before another writer takes over, confirm the previous worker has stopped writing or isolate the new work. Compare partial edits with the state at assignment, preserve valid work and user edits, and give the new owner only the missing outcome and its check. If the pool has no capacity, the lead can take the slice directly. A helper waiting for another helper must return control instead of tying up the last slot.

## Run, pause, or resume

For extended work, keep a compact record of the last verified result, material decisions, and next unresolved risk in the current task. Use an existing project artifact only when someone needs a durable handoff. Keep routine progress internal.

**Stop on completion.** Once the agreed checks pass and confirmed review findings have been addressed, deliver. Park newly discovered feature ideas. Run another review only on a changed area or a concrete new concern.

**Stop on a genuine blocker.** Retry only when an input, environment condition, or testable hypothesis has changed. If the same failure recurs, inspect its cause. When a missing decision or access belongs to the user, stop and ask immediately. Give the shortest question that unblocks progress. Keep the reproduction and ruled-out causes available if the user asks for detail.

Bound uncertain investigations before dispatching them. For example, ask a worker to reproduce one timeout and compare the client and server timestamps. If that evidence is inaccessible, have the worker return the gap. If successive attempts produce neither a new observation nor a narrower explanation, close that line of investigation. Apply the same rule if successive review fixes keep reintroducing each other's failure.

Only monitor an external run when the user requested that scope. A transient infrastructure failure can justify a bounded retry. Before repeating an operation that writes externally, check whether the first attempt already took effect. End the watch at the requested milestone. Report a terminal failure if no in-scope recovery is available.

For a pause, leave a precise restart point. Record the current files or revision, what actually passed, any in-flight operation, and the next action. On resumption, compare that account with the current tree or job state and recheck evidence affected by intervening changes. Preserve the user's constraints about commits and publication throughout.

## Deliver at the requested boundary

Local implementation ends with a reviewable change and verification results. When publication is requested, inspect exactly what will be included and keep unrelated user changes out. If a PR is part of the task, use the intended base, describe the behavior and how it was checked, and verify the resulting link and revision. When responding to feedback, evaluate it against the current code and cite the path that supports a fix or dismissal. If the user requested monitoring, follow the resulting checks through their requested endpoint.
