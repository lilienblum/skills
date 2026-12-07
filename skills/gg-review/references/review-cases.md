# Review cases

Use these cases within the requested scope. For each suspected defect, trace a real caller and look for a guarantee that rules the failure out.

## Data that outlives a request

Open a value written by the old code with the new reader. Check what absent fields, old enum values, an empty collection, or explicit null mean in practice. If old and new versions can run together, check writes in the reverse direction as well. For a migration, trace an interrupted run, its restart, and an update arriving while a batch is in progress.

Suppose a new field defaults to “visible” on creation. A read of a record saved last week can bypass creation entirely. Find the read-time default or evidence that every supported record was migrated before the reader can run.

## Requests that share work or state

Identify everything that affects a result, then compare it with the cache key, deduplication key, or shared field. Change one input across two calls on the same live instance. Recreating the service between calls can hide the bug.

For a write with retries, interrupt immediately after the side effect and before its acknowledgement. Determine whether a repeat can double-apply it, return a different result, or lose completed work. For async work, test what happens if the older request finishes last or its owner disappears. Verify that the failure is possible under the actual lifetime and scheduling model.

## Permissions and external input

Follow the identity and resource ID all the way to the read or write. Check alternate entries such as bulk operations, background jobs, and direct API calls when they reach changed code. A hidden button cannot establish a server-side permission check. For a suspected injection or disclosure, identify the route by which untrusted input or private data reaches the affected operation, including any escaping or filtering applied along the way.

## Public behavior and interaction

Trace the changed contract through its consumers. A return type can still compile while reversing the meaning of an empty value. For a CLI, check exit codes and output streams that scripts consume. For UI, follow the action from keyboard or pointer through completion, cancellation, and the next focused control when the patch changes those paths. Check what users see after a failed save or a second submission.

## Complexity, cost, and tests

Count work against realistic inputs. Show how a query per list item, an unbounded buffer, or repeated parsing affects the actual caller. For an abstraction concern, demonstrate a concrete maintenance cost, such as two places that must agree on the same rule, and where that rule could live once.

Read the assertions. Could the test pass if the promised behavior were removed? If a mock manufactures the very result under review, trace one path with the real component. If the suite tests only new records, try an old one. Describe the missing scenario precisely and distinguish missing evidence from a demonstrated production failure.

## Weigh findings and prior feedback

Order by consequence and reach. Cross-account disclosure or irreversible loss usually blocks a merge. A wrong result on a supported input deserves a finding even if it is uncommon. A theoretical limit with no reachable trigger needs more investigation before it belongs in the review.

Treat human and automated review comments as claims to verify against the current revision. A stale line number can still point to a live bug. Conversely, if a guard makes a proposed failure unreachable, identify that guard and move on. Repeated requests to fix the same root cause should produce a single actionable finding.
