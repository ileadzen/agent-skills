# Installing the `leadzen-events-integration` skill

A portable skill that teaches an AI coding agent how to integrate an application as an **event producer** for LeadZen's Public Events API (`POST /webhooks/events`). Drop it into any repo whose agent needs to emit events to LeadZen (e.g. Helix).

The skill is a single self-contained folder:

```
leadzen-events-integration/
  SKILL.md      # the skill (all content inline; no external dependencies)
  INSTALL.md    # this file
```

## Claude Code

**Per project (recommended — commit it so the whole team gets it):**
```bash
mkdir -p .claude/skills
cp -R path/to/leadzen-events-integration .claude/skills/
git add .claude/skills/leadzen-events-integration && git commit -m "Add leadzen-events-integration skill"
```

**Personal (all your projects):**
```bash
mkdir -p ~/.claude/skills
cp -R path/to/leadzen-events-integration ~/.claude/skills/
```

Claude Code auto-discovers the skill from its `description` frontmatter — no registration needed. Verify it loaded with `/skills` (or `/context`); the agent invokes it when a task matches (e.g. "notify LeadZen when an order ships").

## Codex

Codex reads `AGENTS.md` automatically. Make the skill discoverable by referencing it there:

```bash
mkdir -p .codex/skills
cp path/to/leadzen-events-integration/SKILL.md .codex/skills/leadzen-events-integration.md
```

Then add a pointer to your repo's `AGENTS.md`:

```markdown
## Skills
- **LeadZen event integration** — when emitting events to LeadZen's Public Events API
  (`POST /webhooks/events`), follow `.codex/skills/leadzen-events-integration.md`.
```

(Alternatively, paste the body of `SKILL.md` directly into `AGENTS.md` under a "LeadZen events" heading.)

## Configuration the integrating app needs

Regardless of tool, the app that emits events needs, from LeadZen:
- `LEADZEN_HOST` — the base URL.
- `LEADZEN_TOKEN` — your company's event webhook token (query param `token`).
- The list of **event names enabled for your company** (an unconfigured event returns `404`).

Store `LEADZEN_TOKEN` as a secret/env var — never commit it.

## Updating

Re-copy the folder to pick up a new version. The skill is versioned by the LeadZen Public Events API contract (ADR-007 / `DOCS/PUBLIC_EVENTS_API.md` in the LeadZen repo); when that contract changes, this skill is updated at the source and re-published.
