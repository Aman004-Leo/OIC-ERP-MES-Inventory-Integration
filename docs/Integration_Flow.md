# Integration flow walkthrough

Seven overall designer views were reviewed in upload order. Names below are deliberately generalized; original client-identifying photographs are not published.

| View | Visible sequence | Interpretation |
| --- | --- | --- |
| 1 | Schedule → Assign → Map → list-files Invoke | Initialize and discover source files |
| 2 | File availability scope → processing scope → Switch (item count > 0) → For Each → per-file Scope | Gate processing and iterate files |
| 3 | Download Map/Invoke → Stage File read → Stage File read → tracking insert Map/Invoke → Assign | Retrieve, read and record file details |
| 4 | Tracking insert → Assign → remove-file Map/Invoke → target-format Map → Stage File write → Stage File read | Remove source file and prepare staged target data |
| 5 | Update-call Scope → While → service Scope → Map → Invoke → Assign | Call target service within retry-capable control flow |
| 6 | Service Default Handler → Switch → retry condition / Otherwise → Assign and Wait / Assign | Handle invocation faults and evaluate retry limit |
| 7 | Outcome Switch → inventory update success route or Otherwise → processing-detail Map/Invoke on both | Update tracking details for the selected outcome |

## Normal path

```mermaid
flowchart TD
 A[Schedule] --> B[Initialize and list files]
 B --> C{Item count > 0}
 C -->|Yes| D[For each file]
 D --> E[Download and read staged source data]
 E --> F[Insert tracking details]
 F --> G[Remove source file]
 G --> H[Write and read target-format staged file]
 H --> I[Scoped target service call]
 I --> J{Success condition}
 J -->|Yes| K[Update processing details]
 J -->|Otherwise| L[Alternate update processing details]
 C -->|No| M[Branch not visible]
```

The screenshots do not establish exact mapping rules, loop exit conditions, no-file route, global handler, or processing behavior after a per-file fault. No archive or error-folder move is visible; do not infer one. Source removal before the downstream call is shown, but its exact operation semantics and recovery guarantees are unknown.
