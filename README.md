# agent-skills

Personal collection of custom AI agent skills by [yanyun340](https://github.com/yanyun340).

## Skills

### [`fullstack-integration-audit`](skills/fullstack-integration-audit/SKILL.md)

Deep full-stack integration, security, and alignment audit skill designed for milestones, multi-session merges, and pre-deployment gates.

**Key workflow & checks:**
- **Phase 1 — Coverage Ledger**: Inspect spec/contract docs, backend entry points, persistence, auth/rate-limits, LLM/external clients, frontend state/sync/SSE clients, and offline fallbacks before reporting.
- **Phase 2 — Multi-Layer Checklist**:
  - **Axis A (P0 Blockers)**: Credential isolation, SSRF & URL validation, full rate-limit & cost amplification audit, SSE/streaming & async queue resilience, multi-tenant isolation & proxy IP handling.
  - **Axis B (P1 Contract & Multi-Channel Alignment)**: Split-brain / lost-update protection, schema & field drift, single source of truth parity, startup/concurrency races, tenant header propagation & multi-window state sync.
  - **Axis C (P2/P3 Hygiene)**: SSE client hygiene, DOM/XSS hygiene, evaluation/metrics integrity, dual-theme UI polish, PWA offline shell & manifest hygiene.
- **Phase 3 — Evidence Verification**: Anti-false-positive gate requiring exact `file:line` citations and concrete trigger-path tracing.
- **Phase 4 — Two-Axis Report & Remediation Lock**: Non-blended verdicts (*Contract & Integration Alignment* vs. *Security & Engineering Quality*), split-brain Mermaid diagram, severity-grouped findings, and regression test locks for P0/P1 fixes.
- **Anti-Rationalization Table**: Guards against common shortcuts (e.g., assuming green unit tests imply cross-layer integration or ignoring secondary endpoints).

## Installation

### Option 1: Install via `skills` CLI

```bash
npx skills add yanyun340/agent-skills
```

### Option 2: Manual copy

Copy `skills/fullstack-integration-audit` into your agent's skills directory:

- **Antigravity / Gemini**: `~/.gemini/config/skills/fullstack-integration-audit/`
- **Shared Agents**: `~/.agents/skills/fullstack-integration-audit/`
- **Claude Code**: `~/.claude/skills/fullstack-integration-audit/`
