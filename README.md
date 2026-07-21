# Scribe skill

The installable [Agent Skill](https://code.claude.com/docs/en/skills) for
**[Scribe](https://scribe.skeptrune.com)** — a collaborative markdown editor.
It teaches coding agents (Claude Code, Cursor, and others) to create, edit,
search, comment on, and suggest edits to Scribe documents over the REST API,
merging their edits safely into live collaborative sessions.

## Install

```sh
npx skills add skeptrunedev/scribe-skill
```

No repository access required — this repo is public. Alternatively, fetch the
skill file directly (the app serves it publicly):

```sh
mkdir -p ~/.claude/skills/scribe
curl -s https://scribe.skeptrune.com/skill.md -o ~/.claude/skills/scribe/SKILL.md
```

## Get an API key

Mint one in the app at **Settings → API keys** (`scrb_agt_...`). Give it to the
agent via the `SCRIBE_API_KEY` environment variable — store it in a gitignored
`.env` or your agent's secret store, **not** a version-controlled shell profile.

## Docs

- App: https://scribe.skeptrune.com
- Agent guide: https://scribe.skeptrune.com/docs/agents
- API reference: https://scribe.skeptrune.com/docs/api-reference/overview

---

The canonical skill is served at <https://scribe.skeptrune.com/skill.md>; this
repo mirrors it for one-command `npx skills add` installs.
