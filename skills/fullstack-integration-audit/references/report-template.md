# Full-Stack Integration Audit — Report Template

Use this exact skeleton for Phase 4 output. Do not blend the two verdict axes, and never output plaintext secrets/tokens/cookies in any section.

```markdown
## Audit Summary

- **Target Scope**: `<repo / branch / commit or milestone>`
- **Contract Baseline**: `<spec files read, or "Inferred from routes/schemas/callers (missing spec logged)">`
- **Baseline Checks**: `<test & read-only secret scan results>`

### Verdicts (Non-Blended)

| Axis | Verdict | Notes |
|---|---|---|
| **Axis 1 — Contract & Integration Alignment** | `Pass` / `Needs Fixes` / `Split-Brain` | `<1-line summary>` |
| **Axis 2 — Security & Engineering Quality** | `Pass` / `Needs Hardening` / `Blocked` | `<1-line summary>` |

---

## Phase 1: Coverage Ledger

| Layer / Module | Files Inspected | Notes |
|---|---|---|
| Spec / Schema / Contracts | `...` | `...` |
| Backend Entry Points & Auth/Rate-Limit | `...` | `...` |
| Persistence / ORM / Write Queues | `...` | `...` |
| External / LLM / MCP / Webhook Channels | `...` | `...` |
| Frontend State / Sync / Fetch / SSE | `...` | `...` |
| Offline / PWA / Secondary Windows | `...` | `...` |

---

## Phase 2: Axis Coverage Matrix

Mark every item `Pass`, `Risk`, or `N/A (<reason>)`:

- **Axis A (P0 Blockers)**:
  - A1 Credential Isolation: `...`
  - A2 SSRF & URL Validation: `...`
  - A3 Rate-Limit & Cost Amplification: `...`
  - A4 Streaming & Async Persistence Resilience: `...`
  - A5 Multi-Tenant Isolation, Proxy IP & Eviction Safety: `...`
- **Axis B (P1 Contract & Multi-Channel Alignment)**:
  - B1 Split-Brain & Lost-Update Protection: `...`
  - B2 Schema & Field Drift: `...`
  - B3 Single Source of Truth Parity: `...`
  - B4 Startup & Concurrency Races: `...`
  - B5 Header Propagation & Multi-Window State Sync: `...`
- **Axis C (P2/P3 Hygiene)**:
  - C1 SSE Client Hygiene: `...`
  - C2 DOM / XSS Hygiene: `...`
  - C3 Evaluation / Metrics Integrity: `...`
  - C4 UI Polish & Dual-Theme Hygiene: `...`
  - C5 PWA Offline Shell & Manifest Hygiene: `...`

---

## Cross-Layer Drift / Split-Brain Diagram

*(Include when any cross-layer disconnect or split-brain path exists; omit otherwise.)*

```mermaid
flowchart LR
    UI["Frontend / Secondary Window"] -->|...| API["Backend Route / Middleware"]
    EXT["MCP / Webhook / CLI"] -->|...| STORE["Persistence / ORM"]
    API -->|...| STORE
```

---

## Findings

*(Group under `### P0 — Blockers`, `### P1 — Cross-Layer Drift`, `### P2 — Logic & UX`, `### P3 — Hygiene`. Omit empty severity sections.)*

#### [P0-1] `<Short descriptive title>`
- **Severity**: `P0` (`P0` / `P1` / `P2` / `P3`)
- **Location**: [`<file>:<line>`](file:///abs/path/to/file#L10-L20)
- **Trigger Path**: `<input -> handler -> state/output>`
- **Evidence**: `<concrete code behavior or redacted secret location; NEVER plaintext credentials>`
- **Fix**: `<concrete remediation steps>`
- **Regression Test**: `<test file & assertion locking this fix>`

---

## Definition of Done

- [ ] Coverage ledger closed with zero skipped boundary modules
- [ ] All Axis A/B/C items explicitly marked `Pass`, `Risk`, or `N/A`
- [ ] All P0/P1 findings backed by `file:line`, trace, and regression test plan
- [ ] Zero plaintext secrets/tokens/cookies in report
- [ ] Zero unverified suspicions remaining
```
