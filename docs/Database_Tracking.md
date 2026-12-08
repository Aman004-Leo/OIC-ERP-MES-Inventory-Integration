# Database file processing lifecycle

## Purpose

Track each file from intake to final MES processing outcome. The designer views show an initial database insert following the source Stage File reads, then a final database update on each of the two post-invocation Switch routes.

## Observed action sequence

1. Download the file and perform the source Stage File reads.
2. Map and invoke the initial database insert for file details.
3. Perform the assignment, source removal and target-format staging.
4. Invoke the target MES within the scoped While/retry design.
5. Evaluate the inventory update success condition.
6. On the success route, map and invoke the database update for file process details.
7. On the Otherwise route, map and invoke the database update for file process details with the intended unsuccessful outcome.

Both final routes update database tracking information. The exact update expressions and values are withheld. Unexpected faults may prevent execution from reaching either final update.

## Logical state model (illustrative only)

```mermaid
stateDiagram-v2
    [*] --> Registered: Initial DB insert
    Registered --> Processing: Stage and invoke target
    Processing --> Processing: Retry if eligible
    Processing --> Succeeded: Success route / DB update
    Processing --> Failed: Otherwise route / DB update
```

These are conceptual states, not actual database status literals. The Processing transition does not imply a separate database update during each retry.

## Generic reference data

| Logical attribute | Purpose |
| --- | --- |
| File tracking identifier | Correlate the initial insert and final update |
| Source file reference | Identify the processed input |
| Processing outcome | Distinguish successful and unsuccessful processing |
| Completion time | Record the final outcome time if supported |
| Error summary | Capture sanitized failure context if supported |
| Attempt count | Record retry information if supported |

This is a suggested information model, not an actual schema, mapping, or SQL implementation. The observed design establishes the insert and update actions, but not which columns they populate.

## Reliability and verification

Use a stable correlation key in an independent reference implementation to update the original row and avoid duplicate records during retry. Verify both final branches against a synthetic database. Check that a database update failure after target success does not cause blind resubmission; an unresolved row may require reconciliation. Because source removal precedes target delivery, confirm that a recoverable payload exists before deleting any source file.

No actual database configuration, table names, status codes, SQL, internal identifiers or runtime evidence are included.
