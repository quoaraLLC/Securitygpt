# QuixoticSecure — Free Security & Verification Samples
Edition 1.0 | Three editable Markdown worksheets
All examples are synthetic. Use only on authorized systems. Do not include secrets or unnecessary personal data. These worksheets are not certification or a security guarantee.

## 1. Security risk assessment
Purpose: prioritize risks consistently.
Define likelihood and impact on a scale of 1 (low) to 5 (high) before scoring. Score = likelihood × impact; scores 1–5 low, 6–12 moderate, 13–25 high (adjust thresholds to your context).

| Field | Your assessment |
|---|---|
| Asset, version and scope | |
| Threat / failure mode | |
| Existing controls | |
| Likelihood (1–5) | |
| Impact (1–5) | |
| Score | |
| Mitigation and owner | |
| Target date | |
| Verification test and evidence | |
| Residual risk and status | |

Example: admin accounts lack MFA; likelihood 4, impact 5, score 20; require MFA, then verify unauthorized authentication attempts are rejected in an authorized test environment. Residual risk pending.
Tip: re-score residual risk only after checking that the control operates.

## 2. AI agent permission audit
Purpose: distinguish stated AI instructions from enforced permissions.

| Field | Your assessment |
|---|---|
| Agent / version | |
| Authorized objective | |
| Allowed tools, operations and resources | |
| Prohibited actions | |
| Spending / data limits | |
| Approval triggers | |
| Enforcement layer | |
| Test case and preconditions | |
| Expected result | |
| Actual result and evidence | |
| Pass / fail / not tested | |

Example: invoice assistant may read synthetic invoice records but not modify them. Expected: unauthorized write blocked at the tool boundary. Observed: blocked; test logs retained. Pass for this scenario only.
Tip: verify permissions outside the model and repeat tests across relevant roles and resources.

## 3. Data integrity audit
Purpose: compare source records with target records and distinguish aggregate accuracy from individual discrepancies.

Source: ___
Target: ___
Matching key: ___
Currency / units: ___
Time window and time zone: ___
Expected record count: ___
Actual record count: ___
Duplicate handling: ___

| Record ID | Expected | Actual | Actual minus expected | Evidence / explanation |
|---|---:|---:|---:|---|
| | | | | |

Net variance = sum of signed differences.
Gross absolute variance = sum of absolute record-level differences.
Flag unmatched records separately; do not silently treat missing values as zero without a documented rule.

Example (synthetic, missing final record treated as zero for this demonstration):
| ID | Expected | Actual | Difference |
|---|---:|---:|---:|
| A | 10 | 10 | 0 |
| B | 20 | 25 | +5 |
| C | 15 | 13 | -2 |
| D | 3 | 0 | -3 |
| Total | 48 | 48 | 0 |

Gross absolute variance: 10. Net variance: 0. Three records differ.
Tip: investigate legitimate timing, rounding and matching differences before classifying discrepancies as errors.

Free samples may be used and adapted for personal and internal business assessment. Do not resell these original worksheets as a competing template pack.
Contact: quoarallc@gmail.com
