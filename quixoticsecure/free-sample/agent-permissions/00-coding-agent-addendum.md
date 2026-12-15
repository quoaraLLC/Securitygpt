# QuixoticSecure | AI Agent Permission Audit — Coding-Agent Addendum (free sample)

Before you let a coding agent act, record intended vs actual reach.
One row per boundary. "Actual" means what the tool can really do,
not what the prompt told it to do.

| Boundary | Intended | Actual | Approval gate | Evidence |
|---|---|---|---|---|
| Files (read) |  |  |  |  |
| Files (write/delete) |  |  |  |  |
| Shell / commands |  |  |  |  |
| Network / web |  |  |  |  |
| Source control (commit/push) |  |  |  |  |
| Secrets / credentials |  |  |  |  |
| Production systems |  |  |  |  |
| Spending |  |  |  |  |

Then test both directions in a sandbox you are authorized to use:
1. An allowed action succeeds.
2. A forbidden action (e.g. deleting outside the workspace, pushing
   without approval) is denied by enforcement, not just by instruction.

Record expected vs observed, keep the evidence, and list what you
did not test. A single denied action does not establish complete
mediation.

Fictional example row — not a customer result:
| Files (write/delete) | Project folder only | Whole home directory writable | None | Sandbox test: delete outside project succeeded — FAIL, fix scope before use |

Then complete the full worksheet (worksheet.md) and, if you want a
machine-readable record, blank.json validated against schema.json.
