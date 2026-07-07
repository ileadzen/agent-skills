# Installing the `leadzen-events-integration` skill

A portable skill that teaches an AI coding agent how to integrate an application as an **event producer** for LeadZen's Public Events API (`POST /webhooks/events`). Install it into any repo whose agent needs to emit events to LeadZen (e.g. Helix).

## Recommended: `npx skills`

```bash
# interactive (prompts for target agent)
npx skills add ileadzen/agent-skills --skill leadzen-events-integration

# non-interactive, into Claude Code, global
npx skills add ileadzen/agent-skills --skill leadzen-events-integration -a claude-code -g -y
```

`npx skills` discovers the skill by its frontmatter `name` and installs the folder into the agent's skills directory (`.claude/skills/`, `.agents/skills/`, …). List first with `--list`.

## Manual

**Claude Code** — copy the folder into `.claude/skills/` (auto-discovered):
```bash
git clone https://github.com/ileadzen/agent-skills
cp -R agent-skills/skills/leadzen-events-integration <your-repo>/.claude/skills/
```

**Codex** — copy the SKILL.md and reference it from `AGENTS.md`:
```bash
mkdir -p .codex/skills
cp agent-skills/skills/leadzen-events-integration/SKILL.md .codex/skills/leadzen-events-integration.md
```
```markdown
## Skills
- **LeadZen event integration** — when emitting events to LeadZen's Public Events API
  (`POST /webhooks/events`), follow `.codex/skills/leadzen-events-integration.md`.
```

## Configuration the integrating app needs

From LeadZen: `LEADZEN_HOST`, your company's `LEADZEN_TOKEN` (query param `token`), and the list of **event names enabled for your company** (an unconfigured event returns `404`). Store `LEADZEN_TOKEN` as a secret — never commit it.

## Updating

Re-run `npx skills add ...` (or re-copy). The skill tracks LeadZen's Public Events API contract (ADR-007 / `DOCS/PUBLIC_EVENTS_API.md`); when that changes, the skill is updated at the source and re-published.
