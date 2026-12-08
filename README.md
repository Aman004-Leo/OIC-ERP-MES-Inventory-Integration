# Enterprise ERP-to-MES Inventory Integration

**Oracle Integration Cloud Gen 3 · Scheduled orchestration · SFTP · SOAP · XML · Database tracking · Retry handling**

A confidentiality-safe, documentation-based portfolio case study of a scheduled manufacturing inventory acknowledgement integration. It illustrates how a source ERP file can be retrieved, staged and transformed for a target manufacturing execution system (MES), with file processing records and controlled service retries.

## Business problem

Manufacturing systems need consistent inventory transaction information across enterprise and execution applications. File-based exchange requires reliable intake, transformation, status tracking and downstream failure handling. This design aims to reduce manual file processing and make failed transactions easier to investigate; no measured production benefits are claimed.

## Architecture

```mermaid
flowchart TD
    A[Source ERP file location] --> B[Scheduled OIC file discovery]
    B --> C{Files available?}
    C -->|Yes| D[Per-file scope: download and stage reads]
    D --> E[DB: insert initial file processing record]
    E --> F[Source file removal action]
    F --> G[Write and read target-format staged data]
    G --> H[Scoped MES service call with retry loop]
    H --> I{Inventory update success?}
    I -->|Yes| J[DB: update file process details - success]
    I -->|Otherwise| K[DB: update file process details - failure]
    C -->|No| L[No-file behavior not shown]
```

The diagram is a generic reconstruction of visible design actions, not an execution trace. It omits proprietary implementation details. Source removal is visibly positioned before the target call; durability and replay safeguards are not established.

## Core capabilities

- Scheduled file discovery and item-count routing.
- Per-file iteration and nested scopes.
- File download and multiple Stage File operations.
- Database-backed file processing lifecycle: insert initial file details before source removal; after the MES outcome switch, map and invoke the database update in both the success and failure routes.
- Target service invocation inside a While loop with scoped default fault handler.
- Retry-limit condition, assignment and wait actions.
- Separate success and otherwise processing routes.

## Database file processing lifecycle

The initial database insert registers each downloaded file for processing. After staging, transformation and the scoped MES call/retry loop, the outcome Switch selects either the inventory-update success route or the Otherwise route. Both routes contain a mapper and database invoke to update file process details. The intended design correlates these updates with the initial file record, recording the final processing outcome rather than inserting a new record for every retry. Actual key fields, status values and database schema are confidential and not verified.

See [Database tracking design](docs/Database_Tracking.md) for the generic lifecycle and recovery considerations.

## Technology stack

| Area | Technology |
| --- | --- |
| Platform | Oracle Integration Cloud Gen 3 |
| Source connectivity | FTP adapter actions; SFTP transport is the described project context |
| Target connectivity | SOAP web service (described project context) |
| Transformation | OIC Mapper, XML, Stage File |
| Tracking | Database-oriented invoke actions |
| Control flow | Schedule, Assign, Switch, For Each, Scope, While, Wait |
| Fault handling | Scope default handler, bounded-retry design |

Specific transport settings, SOAP operation, schema and database technology are not disclosed or independently verified by the workflow views.

## Repository guide

| Document | Purpose |
| --- | --- |
| [Architecture](docs/Architecture.md) | System boundaries and logical diagrams |
| [Integration flow](docs/Integration_Flow.md) | Seven workflow sections and observed actions |
| [Technical design](docs/Technical_Design.md) | Components, staging, tracking and control flow |
| [Database tracking](docs/Database_Tracking.md) | Initial insert and final success/failure updates |
| [Error handling](docs/Error_Handling.md) | Retry design and recovery considerations |
| [Example payloads](examples/README.md) | Independently authored synthetic XML |
| [Test cases](docs/Test_Cases.md) | Planned scenarios and acceptance criteria |
| [Test matrix](testing/test-cases.csv) | Nine proposed tests, none marked passed |
| [Assumptions and limitations](docs/Assumptions.md) | Evidence boundaries and confidentiality |

## Evidence and confidentiality

Seven user-provided overall workflow photographs informed this generic documentation. They are design evidence only, not runtime test results. No actual test execution evidence was provided. All XML and test cases are synthetic reference examples; they are not exported schemas, actual payloads or verified results.

Raw client-system images, client and vendor-specific identifiers, actual filenames, connection settings, internal URLs, credentials, WSDL/XSD, database schemas, mappings and integration archives are excluded. This repository is not an importable OIC application. Keep private until all sharing rights are confirmed.
