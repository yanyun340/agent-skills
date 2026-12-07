# agent-skills

Personal collection of custom AI agent skills by [yanyun340](https://github.com/yanyun340).

## Skills

### [`fullstack-integration-audit`](skills/fullstack-integration-audit/SKILL.md)

Deep full-stack integration, security, and alignment audit skill designed for milestones, multi-session merges, and pre-deployment gates. Self-contained and condition-gated: primary fit is Web/API full-stack apps (Node/TS, HTTP/SSE/WS, ORM/file persistence, multi-channel writers), while non-applicable checks resolve cleanly to `N/A`.

**Includes:**
- [`SKILL.md`](skills/fullstack-integration-audit/SKILL.md) — 4-phase audit protocol, condition-gated Axis A/B/C checklists, secret-redaction & missing-spec fallbacks, anti-rationalization table, and Definition of Done gate.
- [`references/report-template.md`](skills/fullstack-integration-audit/references/report-template.md) — Standardized two-axis report skeleton (Coverage Ledger, Axis Coverage Matrix, split-brain Mermaid diagram, and structured finding fields).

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
