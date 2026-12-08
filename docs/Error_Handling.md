# Retry and exception handling

## Observed service-level design

The service invoke is contained in a service scope nested within a While loop and an enclosing update-call scope. The service default handler contains a Switch with a visible retry condition comparing a counter to a retry limit. The retry route has an Assign followed by Wait; the Otherwise route has an Assign. The success path after invocation also has an Assign.

```mermaid
flowchart TD
 A[While loop] --> B[Service scope: map and invoke MES]
 B -->|Normal return| C[Assign service result]
 B -->|Technical fault| D[Default fault handler]
 D --> E{Counter below retry limit?}
 E -->|Yes| F[Assign retry state]
 F --> G[Wait]
 E -->|Otherwise| H[Assign alternate state]
 G -. Subject to loop condition .-> A
 C --> I[Post-loop outcome switch]
 H -. Subject to loop condition .-> I
 I -->|Success| J[DB: update file process details - success]
 I -->|Otherwise| K[DB: update file process details - failure]
```

This diagram is conceptual. The exact counter initialization, increments, loop termination, wait duration, and status values are not visible. The presence of a retry mechanism is observed; its bounded execution and runtime behavior are not verified. No rethrow or global handler is visible in the supplied images.

## Final outcome persistence

The success and Otherwise routes each contain a database update invocation after the retry-capable service section. The intended behavior is to persist the final processing outcome for the file, including a failure outcome when retry exhaustion reaches the Otherwise route. An unexpected fault before or within the update can leave the original record unresolved; recovery and reconciliation are not verified. See [database tracking](Database_Tracking.md).

## Proposed safe retry policy

For an independent reference implementation, retry transient technical faults only, cap attempts, use a configurable delay, and record exhausted attempts. Do not automatically retry permanent validation failures. Confirm target-side idempotency before retrying an ambiguous timeout, because the first call might already have applied the transaction.

## Recovery considerations

| Failure | Proposed handling (not verified implementation) |
| --- | --- |
| File listing or download failure | Record and surface the failure; avoid destructive removal |
| Malformed source file | Preserve input and record a validation error |
| Tracking insert failure | Do not remove the source file before durable capture |
| Target transient fault | Retry within configured bounds |
| Retry exhausted / permanent failure | Persist a failure outcome and preserve recoverable data |
| Target succeeded but status update failed | Reconcile using stable transaction identity; avoid blind resubmission |

Source removal is shown before target delivery, making recovery after downstream failure an important review item. A tracking row alone does not prove that the original payload is recoverable.
