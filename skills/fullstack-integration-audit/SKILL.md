---
name: fullstack-integration-audit
description: >-
  Deep full-stack integration, security, and alignment audit for milestones,
  multi-session merges, and pre-deployment gates. Combines a coverage ledger,
  evidence verification, two-axis non-blended scoring (Contract/Spec Alignment
  vs. Security/Engineering Quality), an anti-rationalization table, and a
  specialized checklist for frontend-backend disconnects, split-brain writes,
  LLM credential/SSRF/rate-limit gaps, SSE resilience, and offline fallbacks.
  Use when the user asks to audit a full-stack codebase across layers, check
  frontend vs. backend disconnects, or review milestones before deployment.
  For quick single-diff / small-task reviews, use code-review-and-quality instead.
---

# Full-Stack Integration & Alignment Audit

## Scope & When to Use
- **Use this skill** after completing a major milestone, merging parallel/multi-session work, or before cloud deployment when frontend, backend, external APIs, streaming (SSE/WS), or multi-channel writers (Webhook / MCP / CLI) must work seamlessly together.
- **Do NOT use this skill** for small single-file diffs or minor bug fixes (prefer `code-review-and-quality`).

---

## Mandatory Audit Protocol (4 Phases)

### Phase 1: Coverage Ledger (Zero Blind Spots)
Before reporting any findings, build a complete **Coverage Ledger** of the modules in scope so no boundary file is skipped:
1. Read the project's spec / plan / contract docs (`PRD.md`, `AGENTS.md`, `V2-PLAN.md`, OpenAPI/schema) first.
2. Enumerate and inspect all backend entry points, storage/persistence layers, auth/rate-limit middleware, upstream/LLM clients, and external channels (Webhook, MCP, CLI).
3. Enumerate and inspect all frontend state/sync modules, API/SSE clients, UI renderers, and offline fallback implementations.
4. Run existing automated tests and secret scans (read-only) to establish the baseline.

### Phase 2: Specialized Multi-Layer Checklist

#### Axis A — Security, Cost & Process Stability (P0 Blockers)
1. **Credential Isolation**: Verify user-supplied custom endpoints or empty keys (e.g., local Ollama) can **never** fall back to inheriting server secrets (`Authorization` header exfiltration).
2. **SSRF & URL Validation**: Verify any server-side `fetch` to user-supplied URLs validates protocol (`http:`/`https:` only), blocks cloud metadata (`169.254.169.254`, `0.0.0.0`, `fe80::`, `100.100.100.200`), and restricts loopback/private networks for remote callers.
3. **Full Rate-Limit & Cost Amplification Audit**: Check **every** endpoint that can invoke paid upstream APIs (not just the primary route — check MCP, Webhook, Eval, Batch, Retry loops). Flag both zero-rate-limit bypasses and `N×` cost amplification (1 quota token triggering `N` LLM calls). Check `X-Forwarded-For` trust boundaries.
4. **Streaming & Async Resilience**:
   - Verify outer `catch` blocks check `res.headersSent` before writing JSON error headers (prevents `ERR_HTTP_HEADERS_SENT` process crashes during SSE/streaming).
   - Verify request timeouts wrap **full stream body consumption**, not just response headers, and propagate client disconnect (`req.on('close')` → `AbortController`).
   - Verify serialized async write queues recover from single rejections (`.catch(() => {})` on queue tail) instead of poisoning all future writes permanently.
   - Verify read-modify-write paths are serialized via an atomic `update()` lock (no concurrent lost updates).
5. **Public Multi-Tenant Isolation, Proxy IP & Eviction Safety**:
   - Verify **every** route (including `/api/mcp`, `/api/ingest`, exports, and digests) enforces consistent tenant isolation (`X-Workspace-Id` / session scope) and gates global/default store access on non-loopback requests.
   - Under `TRUST_PROXY=1`, never blindly take `X-Forwarded-For` index `0` (client-spoofable); prefer single-value edge headers (`cf-connecting-ip` / `true-client-ip`) or count `TRUST_PROXY_HOPS` from the right tail.
   - Ensure read-only lookups for non-existent tenant IDs never create empty files on disk; serialize LRU file eviction and drain (`flush()`) any in-flight per-tenant write queue before `unlink`.

#### Axis B — Frontend ↔ Backend Contract & Multi-Channel Alignment (P1)
1. **Split-Brain & Lost-Update Protection**: If external endpoints (Webhook, MCP, CLI, cron) mutate persisted state, verify that SPA full-state `PUT` saves cannot silently overwrite them (require `revision`/ETag merge + `visibilitychange`/`focus` pull sync + deleted-ID tracking).
2. **Schema & Field Drift**: Cross-check field names across backend writers, frontend readers, state normalizers, and backup/import sanitizers (e.g., `dueDateSource` vs. `manualDue`, `origin`, `reasoning`).
3. **Single Source of Truth Parity**:
   - Check truncation limits (`maxTextChars`), deduplication keys (`groupId::text` vs. global `text`), prompt templates, and fallback model identifiers across frontend & backend.
   - Check **"Test Connection" vs. "Real Execution"** path parity (e.g., browser direct fetch hitting CORS vs. backend proxy).
   - Check **Multi-Channel Parity**: stdio/CLI vs. HTTP endpoints, online API vs. offline fallbacks (spec compliance such as RFC 5545 `DTSTAMP`/folding, date window boundaries, stats definitions).
4. **Startup & Concurrency Races**: Verify async health probes and initial server hydration cannot misclassify online mode or overwrite first-second user input/actions; verify mutually exclusive locks between competing async flows (e.g., text vs. vision extraction).
5. **Header Propagation & Multi-Window State Sync**:
   - Cross-check **every** frontend `fetch` call site (not just the primary sync endpoint) to ensure tenant/auth headers (e.g., `X-Workspace-Id`) propagate wherever the backend reads scoped state.
   - For secondary windows/panels (Document PiP, popups, side drawers, calendar views), verify cross-scope navigation goes through one unified state-transition helper (never mutating raw `activeGroupId` and bypassing form/text sync), and verify fine-grained local mutations (e.g., single-row checkbox toggles) also notify open secondary windows.

#### Axis C — Streaming UX, Evaluation Integrity & DOM Hygiene (P2/P3)
1. **SSE Client Hygiene**: Reuse one shared SSE parser with tail-buffer flush; avoid rebuilding entire container `innerHTML` on every streamed token.
2. **DOM / XSS Hygiene**: Verify dynamic IDs/values interpolated into HTML attributes use `escapeHTML`, and dynamic `querySelector` calls use `CSS.escape`.
3. **Evaluation / Metrics Integrity**: Verify benchmark matchers do not leak unsplit raw text into keyword matching and that KPI labels/denominators cannot mislead reviewers (e.g., 0 hallucinations displaying as "0% block rate").
4. **UI Polish & Dual-Theme Hygiene**: Check semantic color token usage (no hardcoded hex/rgb leaks), `[hidden]` display overrides, hover gating (`@media (hover: hover) and (pointer: fine)`), and `prefers-reduced-motion`.
5. **PWA Offline Shell & Manifest Hygiene**:
   - In zero-build ESM apps, verify `sw.js` `SHELL_ASSETS` precaches **all** `src/**/*.js` modules (lock with an automated test) and bumps `CACHE_NAME` on updates.
   - Verify offline `navigate` fallbacks handle query-bearing `start_url` (e.g., `/?source=pwa`) via `caches.match(req, { ignoreSearch: true })` + `/index.html` fallback, and ensure `manifest.json` splits `purpose: "any"` and `purpose: "maskable"` into separate icon entries.

### Phase 3: Evidence Verification (Anti-False-Positive Gate)
Before including any finding in the report:
- Confirm exact `file:line` citations directly from the code you read.
- Trace the concrete trigger path (input → handler → state/output) to prove the issue is real, not speculative.
- Drop or explicitly downgrade any unverified suspicion.

### Phase 4: Two-Axis Report & Remediation Lock
1. **Never blend into one vague score.** Report two separate verdicts:
   - **Axis 1 — Contract & Integration Alignment** (Pass / Needs Fixes / Split-Brain)
   - **Axis 2 — Security & Engineering Quality** (Pass / Needs Hardening / Blocked)
2. Include a Mermaid **Frontend ↔ Backend Split-Brain / Drift Diagram** when cross-layer disconnects exist.
3. Group all findings by severity (`P0` Blocker / `P1` Cross-Layer Drift / `P2` Logic & UX / `P3` Hygiene) with exact file links and concrete fixes.
4. When executing fixes, group into fine-grained commits by layer, **add a dedicated regression test locking every P0/P1 fix**, and verify in a real browser (including all themes) before closing.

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
