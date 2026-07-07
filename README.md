# ileadzen agent-skills

Portable, installable **skills** for AI coding agents (Claude Code, Codex, Cursor, …) that integrate with ileadzen / LeadZen systems. Compatible with the [`npx skills`](https://skills.sh) tool.

## Skills

| Skill | Use when |
|-------|----------|
| [`leadzen-events-integration`](skills/leadzen-events-integration/) | Integrating an app (e.g. Helix) as an **event producer** for LeadZen's Public Events API (`POST /webhooks/events`) — emitting shipping, payment, purchase, or custom events to trigger LeadZen campaigns/automations. |

## Install

**With `npx skills` (recommended):**
```bash
npx skills add ileadzen/agent-skills --skill leadzen-events-integration
```
Add `-a claude-code` / `-a codex` to target an agent, `-g` for global, `-y` for non-interactive. List what's available with `npx skills add ileadzen/agent-skills --list`.

**Manual (Claude Code):**
```bash
git clone https://github.com/ileadzen/agent-skills
cp -R agent-skills/skills/leadzen-events-integration <your-repo>/.claude/skills/
```

See each skill's `INSTALL.md` for details (including Codex).

## Layout

Skills live under `skills/<name>/SKILL.md` (the layout `npx skills` scans). Each is self-contained.

## Source of truth

`leadzen-events-integration` mirrors LeadZen's Public Events API contract (ADR-007 / `DOCS/PUBLIC_EVENTS_API.md`). Update at the source, then re-publish here. No secrets belong in this repo.
