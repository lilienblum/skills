# Design the change

## Find the owner of the behavior

Trace one real input from its entry point to the result. Identify where the authoritative value lives, who may change it, and how other consumers observe the change. Inspect the code that handles failure on that path. For an existing subsystem, read one neighboring feature to learn which conventions are deliberate.

When a rule starts to spread across layers, follow it through the affected callers. If several need their own translation of the same value, look for one place that can express what it means. Compare the cost of changing that representation with the cost of keeping the rule in sync across callers.

## Make the rule easy to own

- Represent distinct states explicitly when a new rule depends on them. For example, if an operation can be queued, running, or complete, three independent flags permit combinations the caller must interpret. An existing status field might already express the transition.
- Parse external input where it enters. Pass the validated value inward in the form the project uses. Keep policy in the layer that has the information to enforce it. Repeating a weaker check in each caller creates several places to miss the next change.
- Give mutable data a clear owner. When independent jobs can write separate outputs, separate them. When they must update the same value, identify which operation needs to be atomic and what a retry should observe.
- Read the proposed call path as a maintainer would. Inline a pass-through function if it only hides a name or a mutation. Keep a boundary that isolates a real dependency, invariant, or repeated policy. Use a comment for a surprising constraint and the conditions under which it can change.

## Match the technique to the task

**New behavior.** Implement one useful case from entry point to result. Use it to verify the contract between layers before expanding to the remaining requested cases. Keep validation, persistence, and user feedback consistent across alternate ways to perform the same action.

**Refactoring.** Pin current behavior with representative examples before moving code. Include an error result or side effect that might disappear during consolidation. For an internal API replacement, migrate its consumers together and search for the old symbol, serialized names, configuration keys, and fixtures. Remove obsolete paths once their last supported consumer has moved. For public or independently deployed clients, honor the existing compatibility contract. Replay the examples after the move.

**Stored data and rolling changes.** List the versions of reader and writer that can coexist, including records that may sit untouched during a release. Choose a read default, migration, or deployment order that keeps supported combinations usable. For a backfill, define how to resume, avoid clobbering a newer write, and recognize completion. Exercise an older record and a current one. Remove a compatibility path only when there is evidence it is safe to retire.

**Repeated edits.** For a handful of call sites, edit directly. For a broad mechanical change, use a repeatable transformation if that lowers the chance of drift. Preview its matches, inspect atypical cases, run it twice to catch unintended repeated edits, and verify the resulting behavior. Keep the tool in the project only if someone will need it again.

**Visual changes.** Exercise the running app at the affected sizes and states, including loading or error recovery when relevant. Capture the state that demonstrates the change. For a keyboard fix, move focus with the keyboard before taking the screenshot. Inspect the capture and save it somewhere the requester can open after the run. One image usually suffices. Include another when it shows a distinct result, such as a mobile layout that rearranges the controls. For a parity request, capture the reference and the result at matching dimensions and state. Inspect the difference before updating any snapshots.

Before review, read the change from the first caller to the final side effect once more. Remove speculative flags, abandoned experiments, dead compatibility branches, and boilerplate you introduced along the way. Preserve unrelated work already present in the tree.
