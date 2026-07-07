# ileadzen agent-skills

Portable, installable **skills** for AI coding agents (Claude Code and Codex) that integrate with ileadzen / LeadZen systems. Each subfolder is a self-contained skill — copy the one you need into your project.

## Skills

| Skill | Use when |
|-------|----------|
| [`leadzen-events-integration`](leadzen-events-integration/) | Integrating an app (e.g. Helix) as an **event producer** for LeadZen's Public Events API (`POST /webhooks/events`) — emitting shipping, payment, purchase, or custom events to trigger LeadZen campaigns/automations. |

## Quick install

**Claude Code** — copy the skill folder into your project's `.claude/skills/` (auto-discovered):
```bash
git clone https://github.com/ileadzen/agent-skills
cp -R agent-skills/leadzen-events-integration <your-repo>/.claude/skills/
```

**Codex** and full details: see each skill's `INSTALL.md` (e.g. [`leadzen-events-integration/INSTALL.md`](leadzen-events-integration/INSTALL.md)).

## Source of truth

Skills here mirror their system's contract docs — `leadzen-events-integration` tracks LeadZen's Public Events API (ADR-007 / `DOCS/PUBLIC_EVENTS_API.md`). Update at the source, then re-publish here. No secrets belong in this repo.
