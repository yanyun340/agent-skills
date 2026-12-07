---
name: fullstack-integration-audit
description: >-
  Deep full-stack integration, security, and alignment audit for milestones,
  multi-session merges, and pre-deployment gates. Combines a coverage ledger,
  condition-gated multi-layer checks (auth/SSRF/rate-limit, SSE/async
  resilience, frontend-backend contract drift, multi-tenant isolation, PWA),
  evidence verification, two-axis non-blended scoring, and an
  anti-rationalization gate. Primary fit: Web/API full-stack apps (Node/TS,
  HTTP/SSE/WS, multi-channel writers); non-applicable checks resolve to N/A.
  For small single-file diffs or minor bug fixes, run a lightweight single-diff
  review (or `code-review-and-quality` if installed locally) instead.
---

# Full-Stack Integration & Alignment Audit

## Scope & When to Use
- **Use this skill** after completing a major milestone, merging parallel/multi-session work, or before cloud deployment when frontend, backend, external APIs, streaming (SSE/WS), or multi-channel writers (Webhook / MCP / CLI) must work seamlessly together.
- **Primary Stack & Condition Gating**: Tailored for Web/API full-stack codebases (especially Node/TS, Fastify/Express/ESM, database/ORM or file persistence, SSE/WS, and SPA/PWA). Every Phase 2 check carries a `[Condition: ...]` tag — audit it thoroughly when the module exists, and mark it `N/A` in the report when it does not apply (e.g., pure mobile/Flutter apps without PWA/SSE).
- **Do NOT use this skill** for small single-file diffs or minor bug fixes — use a lightweight single-diff review (or `code-review-and-quality` if installed locally) instead.

---

## Mandatory Audit Protocol (4 Phases)

### Phase 1: Coverage Ledger (Zero Blind Spots)
Before reporting any findings, build a complete **Coverage Ledger** of the modules in scope so no boundary file is skipped:
1. Read the project's spec / plan / contract docs (`PRD.md`, `AGENTS.md`, `V2-PLAN.md`, OpenAPI/schema) first.
   - **Fallback when specs are missing**: Derive the effective contract baseline from server routes, schema validators (e.g., Zod/Prisma/OpenAPI), and frontend API callers; record *"Spec / contract documentation missing (baseline inferred from code)"* as a P2/P3 finding.
2. Enumerate and inspect all backend entry points, storage/persistence/ORM layers, auth/rate-limit middleware, upstream/LLM clients, and external channels (Webhook, MCP, CLI).
3. Enumerate and inspect all frontend state/sync modules, API/SSE clients, UI renderers, and offline fallback implementations.
4. Run existing automated tests and read-only secret scans to establish the baseline.
   - **Secret Handling Rule**: Never include raw tokens, API keys, passwords, cookies, or `Authorization` headers in scan output or findings; record only credential type, variable/key name, and `file:line`.

### Phase 2: Condition-Gated Multi-Layer Checklist

Evaluate each item below against its `[Condition]`. If the condition is absent, mark `N/A` rather than inventing findings or skipping silently.

#### Axis A — Security, Cost & Process Stability (P0 Blockers)
1. **Credential Isolation** `[Condition: Custom upstream URLs / user-supplied keys / LLM proxy]`: Verify user-supplied custom endpoints or empty keys (e.g., local Ollama) can **never** fall back to inheriting server secrets (`Authorization` header exfiltration).
2. **SSRF & URL Validation** `[Condition: Server-side fetch to user-supplied or external URLs]`: Verify protocol whitelist (`http:`/`https:` only), blocking of cloud metadata (`169.254.169.254`, `0.0.0.0`, `fe80::`, `100.100.100.200`), and loopback/private network restrictions for remote callers.
3. **Full Rate-Limit & Cost Amplification Audit** `[Condition: Paid upstream APIs / LLMs / metered endpoints]`: Check **every** endpoint that can invoke paid upstream APIs (not just the primary route — check MCP, Webhook, Eval, Batch, Retry loops). Flag both zero-rate-limit bypasses and `N×` cost amplification (1 quota token triggering `N` upstream calls). Check `X-Forwarded-For` trust boundaries.
4. **Streaming & Async Persistence Resilience** `[Condition: SSE/WS streaming or serialized async writes / DB transactions]`:
   - Verify outer `catch` blocks check `res.headersSent` before writing JSON error headers (prevents `ERR_HTTP_HEADERS_SENT` crashes during streaming).
   - Verify request timeouts wrap **full stream body consumption**, not just response headers, and propagate client disconnect (`req.on('close')` → `AbortController`).
   - Verify serialized async write queues recover from single rejections (`.catch(() => {})` on queue tail) instead of poisoning future writes permanently.
   - Verify read-modify-write paths use atomic serialization (an atomic `update()` lock for file stores, or DB transactions / optimistic concurrency such as Prisma `$transaction` / version checks).
5. **Multi-Tenant Isolation, Proxy IP & Eviction Safety** `[Condition: Multi-tenant / workspace scoping / public deployment]`:
   - Verify **every** route (including `/api/mcp`, `/api/ingest`, exports, and digests) enforces consistent tenant isolation (`X-Workspace-Id` / session scope) and gates global/default store access on non-loopback requests.
   - Under `TRUST_PROXY=1`, never blindly take `X-Forwarded-For` index `0` (client-spoofable); prefer single-value edge headers (`cf-connecting-ip` / `true-client-ip`) or count `TRUST_PROXY_HOPS` from the right tail.
   - Ensure read-only lookups for non-existent tenant IDs never create empty files/records; serialize LRU file eviction and drain (`flush()`) any in-flight per-tenant write queue before `unlink`.

#### Axis B — Frontend ↔ Backend Contract & Multi-Channel Alignment (P1)
1. **Split-Brain & Lost-Update Protection** `[Condition: External mutating channels (Webhook/MCP/CLI/cron) + SPA full-state saves]`: Verify full-state `PUT` saves cannot silently overwrite external writes (require `revision`/ETag merge + `visibilitychange`/`focus` pull sync + deleted-ID tracking).
2. **Schema & Field Drift** `[Condition: Always for client-server or multi-layer apps]`: Cross-check field names across backend writers, ORM/DB schemas, frontend readers, state normalizers, and backup/import sanitizers (e.g., `dueDateSource` vs. `manualDue`, `origin`, `reasoning`).
3. **Single Source of Truth Parity** `[Condition: Shared business rules, validation limits, or offline fallbacks]`:
   - Check truncation limits (`maxTextChars`), deduplication keys (`groupId::text` vs. global `text`), prompt templates, and fallback model identifiers across frontend & backend.
   - Check **"Test Connection" vs. "Real Execution"** path parity (e.g., browser direct fetch hitting CORS vs. backend proxy).
   - Check **Multi-Channel Parity**: stdio/CLI vs. HTTP endpoints, online API vs. offline fallbacks (spec compliance such as RFC 5545 `DTSTAMP`/folding, date window boundaries, stats definitions).
4. **Startup & Concurrency Races** `[Condition: Async hydration, startup probes, or competing user actions]`: Verify async health probes and initial server hydration cannot misclassify online mode or overwrite first-second user input/actions; verify mutually exclusive locks between competing async flows (e.g., text vs. vision extraction).
5. **Header Propagation & Multi-Window State Sync** `[Condition: Scoped auth/tenant headers or secondary windows/panels]`:
   - Cross-check **every** frontend `fetch` call site (not just the primary sync endpoint) to ensure tenant/auth headers (e.g., `X-Workspace-Id`) propagate wherever the backend reads scoped state.
   - For secondary windows/panels (Document PiP, popups, side drawers, calendar views), verify cross-scope navigation goes through one unified state-transition helper (never mutating raw `activeGroupId` and bypassing form/text sync), and verify fine-grained local mutations (e.g., single-row checkbox toggles) also notify open secondary windows.

#### Axis C — Streaming UX, Evaluation Integrity & DOM/PWA Hygiene (P2/P3)
1. **SSE Client Hygiene** `[Condition: SSE consumer on client]`: Reuse one shared SSE parser with tail-buffer flush; avoid rebuilding entire container `innerHTML` on every streamed token.
2. **DOM / XSS Hygiene** `[Condition: Raw HTML string interpolation / imperative DOM queries]`: Verify dynamic IDs/values interpolated into HTML attributes use `escapeHTML`, and dynamic `querySelector` calls use `CSS.escape`.
3. **Evaluation / Metrics Integrity** `[Condition: Built-in evals, benchmarks, or KPI dashboards]`: Verify benchmark matchers do not leak unsplit raw text into keyword matching and that KPI labels/denominators cannot mislead reviewers (e.g., 0 hallucinations displaying as "0% block rate").
4. **UI Polish & Dual-Theme Hygiene** `[Condition: Web UI with theming/motion]`: Check semantic color token usage (no hardcoded hex/rgb leaks), `[hidden]` display overrides, hover gating (`@media (hover: hover) and (pointer: fine)`), and `prefers-reduced-motion`.
5. **PWA Offline Shell & Manifest Hygiene** `[Condition: Service Worker / Web App Manifest]`:
   - In zero-build ESM apps, verify `sw.js` `SHELL_ASSETS` precaches **all** `src/**/*.js` modules (lock with an automated test) and bumps `CACHE_NAME` on updates.
   - Verify offline `navigate` fallbacks handle query-bearing `start_url` (e.g., `/?source=pwa`) via `caches.match(req, { ignoreSearch: true })` + `/index.html` fallback, and ensure `manifest.json` splits `purpose: "any"` and `purpose: "maskable"` into separate icon entries.

### Phase 3: Evidence Verification (Anti-False-Positive Gate)
Before including any finding in the report:
- Confirm exact `file:line` citations directly from the code you read.
- Trace the concrete trigger path (`input -> handler -> state/output`) to prove the issue is real, not speculative.
- Verify no plaintext secret, token, password, or cookie is echoed in the evidence snippet (redact to type + variable name + location).
- Drop or explicitly downgrade any unverified suspicion.

### Phase 4: Two-Axis Report & Remediation Lock
1. Read and follow the fixed skeleton in [references/report-template.md](references/report-template.md) so every audit produces consistent, reproducible output.
2. **Never blend into one vague score.** Report two separate verdicts:
   - **Axis 1 — Contract & Integration Alignment** (`Pass` / `Needs Fixes` / `Split-Brain`)
   - **Axis 2 — Security & Engineering Quality** (`Pass` / `Needs Hardening` / `Blocked`)
3. Include a Mermaid **Frontend ↔ Backend Split-Brain / Drift Diagram** when cross-layer disconnects exist.
4. Group all findings by severity (`P0` Blocker / `P1` Cross-Layer Drift / `P2` Logic & UX / `P3` Hygiene) using the template fields (`Location`, `Trigger Path`, `Evidence`, `Fix`, `Regression Test`).
5. When executing fixes, group into fine-grained commits by layer, **add a dedicated regression test locking every P0/P1 fix**, and verify in a real browser (including all themes, when UI applies) before closing.

---

## Anti-Rationalization Table (Never Skip Because...)

| Excuse / Rationalization | Why It Fails | Required Action |
|---|---|---|
| "`npm test` is 100% green, so integration is fine." | Unit tests mock layers independently and miss frontend↔backend field drift, full-`PUT` overwrites, and CORS path splits. | Always trace live cross-layer data flows end-to-end. |
| "It's only for a local demo, SSRF / rate-limit bypass doesn't matter." | Local demos frequently get deployed to cloud PaaS later with a funded API key. | Audit every URL validator and every route touching server keys. |
| "Each file looks clean on its own." | Split-brain bugs live *between* clean files (e.g., backend writes `manualDue`, frontend reads `dueDateSource`). | Compare writers, readers, and sanitizers side by side. |
| "Offline fallback is just a backup, minor differences are okay." | Broken offline specs (e.g., missing `DTSTAMP` in `.ics`, hardcoded `0` conflicts) silently corrupt user exports. | Verify spec and behavioral parity between online and fallback paths. |
| "We added `X-Workspace-Id` on the backend and main `/api/workspaces` sync." | Secondary endpoints (`/api/export/*`, `/api/digest`, `/api/assistant/*`, `/api/mcp`) silently fall back to the shared global store if frontend callers omit the header. | Audit every `fetch()` call site and every server route side by side. |
| "Service Worker caches `/` and `index.html`, so PWA works offline." | Uncached ESM imports under `src/` and query-bearing `start_url` (`/?source=pwa`) break offline cold-starts completely. | Precache all ESM modules, test offline navigation with query params in headless Chromium. |
| "There's no `PRD.md`, so we can't audit contract alignment." | Routes, validators, and UI callers still form an implicit contract that can drift silently. | Infer the baseline from routes/schemas/callers and log missing spec docs as a finding. |

---

## Definition of Done (Audit Closure Gate)

Before closing an audit report (or marking remediation complete):
- [ ] Phase 1 Coverage Ledger accounts for every entry point, storage/ORM layer, client sync path, and external channel in scope.
- [ ] Every Phase 2 check across Axis A, B, and C is explicitly marked `Pass`, `Risk`, or `N/A` (with reason).
- [ ] Every reported finding includes exact `file:line`, concrete `input -> handler -> state/output` trace, redacted evidence (zero plaintext secrets), fix, and regression test target.
- [ ] No speculative or unverified claims remain in the report.
- [ ] If remediation was executed: every P0/P1 fix is locked by a regression test and verified end-to-end after the final edit.
