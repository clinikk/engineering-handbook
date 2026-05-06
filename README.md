# Clinikk Engineering Handbook

Shared engineering rules and AI-assistant guidance for Clinikk.

## Files

- **[CLINIKK_DEV_RULES.md](CLINIKK_DEV_RULES.md)** — Core dev workflow rules. Linear-first ticket discipline, branch naming, cross-repo coordination, safety tooling. Designed to be loaded by AI coding assistants (Cursor, Claude Code, Codex, Windsurf, etc.).

## How to use

### In Cursor
Settings → *Rules, Skills, Subagents* → *+ New* → *Import from GitHub*, paste the **repo URL** (not a file URL — Cursor clones the repo):

```
https://github.com/clinikk/engineering-handbook
```

Cursor will pull `CLINIKK_DEV_RULES.md` from the repo. Set **Apply: Always**.

### In Claude Code / Codex / Windsurf / any tool that supports `AGENTS.md`
Drop the rules into `AGENTS.md` at the root of each Clinikk service repo:

```bash
curl -sSL https://raw.githubusercontent.com/clinikk/engineering-handbook/main/CLINIKK_DEV_RULES.md > AGENTS.md
```

Commit the result. Every modern AI assistant reads `AGENTS.md` natively.

### Manual paste
Open [CLINIKK_DEV_RULES.md](CLINIKK_DEV_RULES.md), copy the contents, paste into your tool's rules / personalization area.

## Updating the rules

Open a PR. After merge, teammates should re-sync their IDE rules (or update their service repo's `AGENTS.md`) so the change propagates.
