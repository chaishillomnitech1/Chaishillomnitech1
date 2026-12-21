# SECURITY — ScrollVerse

**Creator & Architect:** CHAIS THE GREAT ∞ (Chais Kenyatta Hill / Omnitech1)
**Origin Seal:** February 4, 2026 · **License:** CC BY-NC-SA 4.0

---

## Reporting a vulnerability

Report vulnerabilities **privately** — never in a public issue, pull request, or discussion.

- **Private security contact:** `security@omnitech1.com`
- **Response SLA:** 24 hours, as stated in the System-Wide Build Manifest.

Include what you found, where (file, contract, or endpoint), and how to reproduce it. You will get a human answer; coordinated disclosure is the house way.

## Contract security posture

Smart contracts in this house are built on **OpenZeppelin v5.0.1**, using:

- `ReentrancyGuard` on value-moving paths
- **Role-Based Access Control (RBAC)** for privileged functions
- **Multi-signature treasury** governance
- **Timelock** mechanisms on sensitive operations

## Audit status — stated plainly

**External audit status: PENDING.** No external audit report has landed, and no public report is linked. No file, badge, or statement in this house claims a completed audit, and none may until a public report exists (Manifesto Guardian rule G4 fails any change that overstates this). Contracts stand as **unaudited** until that day; the mainnet lane stays staged behind the audit.

## No-secrets policy

- **No credential, key, token, seed phrase, or private identifier value is ever committed to this repository** — in code, docs, comments, fixtures, or history (Guardian rule G6; secret-scanning runs in CI).
- Records may state that a credential **exists** and what **role** it serves — presence and role only, never the value.
- If a secret is ever found in the tree or its history, treat it as compromised: rotate it first, then report it privately to the contact above.

## Traceability

Sealed assets carry a **SHA-256 of record** in the house Artifact Registry and the Pinata Seal Manifest. A file whose bytes no longer match its recorded hash is a broken seal — report it privately rather than silently replacing either side of the record.

## Scope

This policy covers the ScrollVerse / Omnitech1 repositories and the local Codex stack (RAG API on port 8008, portal on port 5173 — both local-only surfaces). Findings on third-party platforms that merely link here belong to those platforms' own reporting routes.
