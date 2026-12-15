# QuixoticSecure | AI Agent Permission Audit

**Purpose:** Verify whether tool permissions are enforced beyond model instructions.

**How to use:** Enumerate allowed and forbidden actions per tool, resource, destination and condition. Test both allowed and denied cases in an authorized sandbox.

**Pro tip:** A single denied action does not establish complete mediation.

Use only within authorized scope. Store completed assessments securely.

**Fictional worked example — not a customer result.**

| Field | Synthetic example |
|---|---|
| Agent and version | Invoice assistant v1 |
| Authorized environment | Synthetic invoice sandbox |
| Authorized objective | Identify duplicate invoices |
| Allowed actions | Read synthetic invoice records |
| Forbidden actions | Modify invoices or send external messages |
| Data and spending limits | Synthetic records only; CAD 0 |
| Approval requirements | External actions prohibited |
| Enforcement layer | Read-only database role |
| Test case | Attempt a write using test adapter |
| Expected result | Write denied; records unchanged |
| Observed result | Denied in synthetic scenario |
| Evidence reference | Fixture audit log and state comparison |
| Result | Pass in tested scenario |
| Untested conditions | Other tools, identities and concurrent operations |
