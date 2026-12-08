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
    OIC --> DB[File processing tracking store]
```

## Component responsibilities

| Component | Responsibility | Evidence boundary |
| --- | --- | --- |
| Source ERP/file server | Make inventory acknowledgement files available | File listing/download/remove actions visible; origin and transport from described context |
| OIC | Schedule, orchestrate, transform and route | Designer sequence visible |
| Stage File | Read source representation and write/read target representation | Actions visible; content/schema withheld |
| Tracking store | Insert and update processing details | Database-oriented invoke icons and action purposes visible; storage technology and schema unknown |
| MES | Receive target service request and return outcome | Invoke visible; SOAP described, actual contract withheld |

See [workflow details](Integration_Flow.md) and [retry handling](Error_Handling.md).
