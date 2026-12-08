# Test scenarios

All cases are proposed acceptance tests for a synthetic sandbox implementation. No runtime screenshots, logs, or passed test results were supplied. The workflow pictures establish design only.

| ID | Scenario | Expected outcome |
| --- | --- | --- |
| TC01 | One valid inventory file | Download, stage, invoke target and update success tracking |
| TC02 | No available files | No file-processing or MES invocation; confirm actual no-file branch |
| TC03 | Multiple valid files | Each file processed and tracked independently |
| TC04 | Invalid XML | Controlled failure and recoverable input; no invalid MES request |
| TC05 | Transient MES fault | Retry within configured limit and update eventual outcome |
| TC06 | Persistent MES fault | Stop at configured limit and record failure |
| TC07 | Tracking insert failure | Protect source data; no unsafe removal |
| TC08 | Duplicate or ambiguous delivery | Prevent unintended repeat inventory application |
| TC09 | Tracking update failure after delivery | Reconcile without blindly resending |

TC04, TC07, TC08 and TC09 include proposed safeguards, not demonstrated behavior. TC02, TC03 and retry outcomes require runtime verification. See the [CSV matrix](../testing/test-cases.csv).

Use a mock MES endpoint and synthetic files. Capture only authorized sanitized evidence. Record actual outcomes independently from expectations.
