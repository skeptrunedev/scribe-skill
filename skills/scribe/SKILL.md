---
name: scribe
description: Create, read, edit, and search notes or docs in Scribe (scribe.skeptrune.com), a collaborative markdown editor, via its REST API. Use when asked to create/edit/search Scribe notes or docs, write into a Scribe workspace, comment or suggest on a Scribe document, or automate collaborative markdown docs through the Scribe API.
---

<!--
Install (public — no repo access needed):
  npx skills add skeptrunedev/scribe-skill

Or fetch it directly (the app serves this file publicly):
  mkdir -p ~/.claude/skills/scribe && curl -s https://scribe.skeptrune.com/skill.md -o ~/.claude/skills/scribe/SKILL.md
-->

# Scribe

Scribe is a collaborative markdown editor at https://scribe.skeptrune.com. Everything the app can do is available over REST at `https://scribe.skeptrune.com/api` — use the API for all tasks.

## Auth (required)

Every request needs an API key in the `SCRIBE_API_KEY` environment variable:

```sh
curl -s https://scribe.skeptrune.com/api/me -H "Authorization: Bearer $SCRIBE_API_KEY"
```

- If `SCRIBE_API_KEY` is unset, stop and ask the user to mint one at https://scribe.skeptrune.com → **Settings → API keys** (keys look like `scrb_agt_...`; **edit** access is required for writes, **comment** keys can read/search plus create comments/suggestions and resolve/reopen threads but cannot edit content or accept/reject suggestions, `read` keys can only read/search).
- Never print or echo the key value.
- When storing the key for the user, prefer a **gitignored `.env`** (or the OS / agent secret store) — never write it into a shell profile that may be under version control (a committed `~/.bashrc` or dotfiles repo would leak it).
- Pass the key by variable exactly as shown — `-H "Authorization: Bearer $SCRIBE_API_KEY"`. Do not wrap the token in quotes and do not copy the value out of a shell `export` line by hand (you'll capture the surrounding quotes). The server tolerates stray quotes, but the clean form avoids confusion.
- Keys act as agent identities: docs you create are owned by the key's agent, and your actions appear in activity feeds with an agent badge.
- Some endpoints (members, invites, sharing, key management) are session-only and return `401 user_session_required` for keys.

## Discover the API first

Before anything nontrivial, fetch the OpenAPI 3.1 spec (public, no auth) and consult it for exact request/response shapes instead of guessing:

```sh
curl -s https://scribe.skeptrune.com/openapi.json
```

53 operations covering docs, folders, content, search, shares, public links, comment/suggestion threads, activity, members, and API keys. It is large; pipe through a filter (e.g. `python3 -c ...` or `jq '.paths | keys'`) rather than dumping it whole. Human-readable reference: https://scribe.skeptrune.com/docs/api-reference/overview

## Core recipes

Base URL `https://scribe.skeptrune.com`; JSON everywhere except document content, which is raw `text/markdown`.

**Markdown line breaks:** a single newline renders as a line break, so stacked lines — a signature, an address, a greeting — appear on their own lines exactly as you write them. Use a **blank line** between blocks to start a new paragraph.

**Create a document** (`scope` is required: `"workspace"` or `"private"`):

```sh
curl -s -X POST https://scribe.skeptrune.com/api/docs \
  -H "Authorization: Bearer $SCRIBE_API_KEY" -H "Content-Type: application/json" \
  -d '{"scope":"workspace","title":"Launch plan"}'          # → 201, {"id":"doc_...", ...}
```

**Linking a doc:** the shareable web URL is `https://scribe.skeptrune.com/doc/<docId>` — it redirects to the canonical `/o/<orgSlug>/d/<docId>/<slug>`, so you don't need the org slug. Give the user that `/doc/<docId>` form; do **not** invent other paths.

**Read content** (returns markdown; the `X-Doc-Version` header names the exact state you read):

```sh
VERSION=$(curl -sD - -o doc.md https://scribe.skeptrune.com/api/docs/$DOC_ID/content \
  -H "Authorization: Bearer $SCRIBE_API_KEY" | grep -i '^x-doc-version:' | tr -d ' \r' | cut -d: -f2)
```

**Edit safely (preferred write)** — PATCH merges your changes into the live document via CRDT, so concurrent human edits survive:

```sh
# ...edit doc.md...
curl -s -X PATCH https://scribe.skeptrune.com/api/docs/$DOC_ID/content \
  -H "Authorization: Bearer $SCRIBE_API_KEY" \
  -H "Content-Type: text/markdown" -H "X-Base-Version: $VERSION" \
  --data-binary @doc.md          # → 200 {"merged":true,...,"version":"..."} (chain the new version)
```

On `409` `version_gone` (base token expired — they only live ~15 writes / 24 h): re-GET the content, reapply your edit, PATCH again with the fresh token. One retry always suffices.

**Full replace** — PUT overwrites unconditionally; add `If-Match: "$VERSION"` (or `X-Base-Version`) to fail with `412 stale_version` instead of clobbering concurrent edits:

```sh
curl -s -X PUT https://scribe.skeptrune.com/api/docs/$DOC_ID/content \
  -H "Authorization: Bearer $SCRIBE_API_KEY" -H "Content-Type: text/markdown" \
  --data-binary @doc.md          # → 200
```

**Search** (FTS across titles + content, `<mark>` highlights in snippets):

```sh
curl -s "https://scribe.skeptrune.com/api/search?q=launch" -H "Authorization: Bearer $SCRIBE_API_KEY"
```

**Comments & suggestions** — list `GET /api/docs/:id/threads`; start `POST /api/docs/:id/threads` (requires `kind` and `anchorJson`); reply `POST /api/threads/:id/messages`; and `POST /api/threads/:id/{resolve,reopen,accept,reject}`. Check the spec for thread body shapes before writing.

**Delete** — `DELETE /api/docs/:id` trashes; `DELETE /api/docs/:id/purge` deletes permanently. Purge any scratch/test documents you created.

## Errors

Every non-2xx response is `{"error":{"code":"...","message":"..."}}`. Branch on `code` (stable): `validation_error`, `unauthorized`, `user_session_required`, `forbidden`, `not_found`, `conflict`, `version_gone`, `stale_version`, `payload_too_large`, `unsupported_media_type`, `internal_error`.
