# Trace invariants and state transitions

For a patch, start with the changed rule or event and trace the readers and writers it affects. For an app-wide audit, work through each in-scope entity and record its guarantees, transitions, and any paths you could not verify.

## Invariants the app relies on

Work backward from a reader that depends on a fact. State the rule precisely, identify the consequence if it is false, and trace each writer that could break it. Include imports, background jobs, and direct API calls when they can write the same data. A type, database constraint, transaction, or single owner may already guarantee the rule. Check what that mechanism covers before recommending another guard.

For example, an app may rely on every workspace having at least one owner. Two owners can each pass a “someone else is still an owner” check and then both leave. Trace whether the count and removal are serialized for that workspace. A finding names the interleaving and the resulting loss of administrative access.

## State machines hidden across fields or callbacks

Pick one entity and follow its lifetime. Infer states from observable combinations of flags, timestamps, record existence, or pending callbacks. For each transition, identify the event, allowed prior state, guard, and side effect. A small table helps when several writers can move the same entity.

Try a repeated, late, or out-of-order event against that map. For example, cancel an upload while its completion callback is pending. Can the callback still publish the file? Check whether the write itself rejects a cancelled upload, even if cancellation occurred after the callback read the state. An implicit machine can be perfectly sound. Report a bug when a reachable transition breaks the promised behavior, and suggest a local guard if that resolves it.

## Choose a correction

Compare fixes on the same failing sequence. For UX, what will the user see and what can they do next? For DX, where would a maintainer change the rule and which test would catch a mistake? For AX, can a coding agent find the rule and run that test? If an agent also uses the app, check how it can tell which action succeeded or whether a retry is safe.

For the upload race, a conditional write may be enough to keep the upload cancelled while preserving the status existing clients expect. Check both event orders, including a normal completion. Prefer the smallest fix that preserves supported behavior. Surface a material tradeoff when the options benefit different callers.
