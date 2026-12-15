# QuixoticSecure — Security Review

Beyond assumptions. Built on evidence.

We test web apps and APIs live, find what's actually exploitable, and show you how to fix it. Authorized, written-scope, non-destructive unless agreed otherwise in writing.

## Case study: Adaptive Spiral

Adaptive Spiral is QuixoticSecure's own API defense layer: time-based signed URLs hiding real routes, Redis probing/brute-force detection, durable PostgreSQL account locks with audit trail, crash recovery and two-person unlock.

We attacked it live on real PostgreSQL 16 and Redis 7 — concurrent transactions, crash injection, dropped connections, replayed and tampered events, forged tokens — fixed what broke, re-ran the same attacks, and got an independent second check from a separate AI reviewer using different tools.

Real findings, proven live:
- Cross-tenant overwrite (critical): two tenants creating the same document ID at the same moment; attacker's content overwrote the victim's. Fixed and re-tested: each tenant keeps its own document.
- Fail-open after a cache wipe (critical): gateway/detector status-string disagreement let a locked account through without the database check. Fixed: unknown results and cache errors fail closed, 503, zero writes.
- Wrong file version shipped (critical): caught by matching file hashes against the audit record.
- Evidence erased on tampering (high): quarantine record now survives a rejected replay.
- Passkeys flagged as cloned (high), break-glass replay (high), equal-version overwrite (medium).

Honest status: Spiral is on HOLD, not released, with open items we list openly. A security vendor that hides its own open findings shouldn't be trusted with yours.

## Review tiers (CAD)

- Quick Check — $500, 2-3 days. Public website and login review: headers, TLS, exposed files, auth flow, common misconfigurations. No code access needed.
- App Review — $1,200, 5-7 days. Quick Check plus your app's code or API: access control, tenant isolation, race conditions, session handling, secrets. Live tests in a copy of your environment.
- Fix and Verify — $2,000, 7-10 days. App Review, then re-test after you fix, with a short retest letter for customers or insurers.

Deliverable: written report, each finding with severity, how we proved it, evidence, and fix guidance. No review guarantees zero vulnerabilities.

Contact: quoarallc@gmail.com
