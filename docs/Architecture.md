# Architecture

The integration bridges a source ERP file exchange and a target MES service through OIC. A tracking store records file processing information. The picture-derived sequence is summarized using generic terminology; no actual system identifiers or connection settings are included.

```mermaid
flowchart LR
    ERP[Source ERP] --> SFTP[Source file server]
    SFTP --> OIC[Scheduled OIC integration]
    OIC --> STAGE[Stage File processing]
    STAGE --> OIC
    OIC --> MES[Target MES service]
    MES --> OIC
    OIC -->|Initial file details INSERT| DB[(File processing database)]
    OIC -->|Success or failure details UPDATE| DB
```

## Component responsibilities

| Component | Responsibility | Evidence boundary |
| --- | --- | --- |
| Source ERP/file server | Make inventory acknowledgement files available | File listing/download/remove actions visible; origin and transport from described context |
| OIC | Schedule, orchestrate, transform and route | Designer sequence visible |
| Stage File | Read source representation and write/read target representation | Actions visible; content/schema withheld |
| Tracking store | Insert and update processing details | Database-oriented invoke icons and action purposes visible; storage technology and schema unknown |
| MES | Receive target service request and return outcome | Invoke visible; SOAP described, actual contract withheld |

## Database interaction sequence

```mermaid
sequenceDiagram
    participant OIC as OIC orchestration
    participant DB as File processing database
    participant MES as Target MES
    OIC->>DB: Insert initial file details
    Note over OIC: Source removal and target staging
    OIC->>MES: Submit inventory acknowledgement (retry-capable)
    MES-->>OIC: Outcome or fault
    alt Inventory update success route
        OIC->>DB: Update file process details - success
    else Otherwise route
        OIC->>DB: Update file process details - failure
    end
```

The sequence describes the intended database interactions shown in the workflow. A fault that prevents reaching the outcome Switch may not execute either update. See [database tracking](Database_Tracking.md) for correlation and limitations.

See [workflow details](Integration_Flow.md) and [retry handling](Error_Handling.md).
