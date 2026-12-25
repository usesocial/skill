# Social agent skill

An agent skill for the [`@usesocial/cli`](https://www.npmjs.com/package/@usesocial/cli) CLI. It teaches supported agents when and how to call `social` to interact with LinkedIn, Instagram, and X — outreach, posting, audience insights, message triage, account research, billing audits — plus how to send useful bug reports and feature requests through `social feedback`.

## What ships

One `social` skill spanning all supported platforms, with progressive-disclosure references loaded only when needed. It auto-triggers on natural intent ("search LinkedIn", "my Instagram DMs", "my saved X posts") and is also invokable as `/social`.

- **`skills/social/SKILL.md`** → `/social` — the shared spine: when to use it, first-use setup probe, invocation conventions, feedback mode, billing, safety, and how to pick a platform reference.
- **`skills/social/references/get-started.md`** — guided onboarding: install check, account setup, provider connection, and first sync with explicit cost consent.
- **`skills/social/references/setup.md`** — install, `social account setup`, account `connect`, scopes/billing, env vars, error catalog, troubleshooting.
- **`skills/social/references/mcp.md`** — hosted MCP URL, OAuth login/consent flow, scopes, and client troubleshooting.
- **`skills/social/references/import.md`** — local SQLite import playbooks for complete already-downloaded exports.
- **`skills/social/references/linkedin.md`** — full LinkedIn command catalog, flags, output shapes, `jq` recipes, and end-to-end playbooks.
- **`skills/social/references/instagram.md`** — full Instagram command catalog, flags, output shapes, `jq` recipes, and end-to-end playbooks.
- **`skills/social/references/x.md`** — full X command catalog, field/expansion presets, output shapes, `jq` recipes, and end-to-end playbooks.

## Text input

All freeform text for posts, captions, comments, messages, message edits, and
connection request notes is sent via stdin. Do not pass text as a positional argument:

```sh
echo "Thanks for the note." | social x message @username
echo "Thanks for the note." | social linkedin message @username
echo "Thanks for the note." | social instagram message chat_id:<chat-id>
echo "Launch day." | social instagram post --media ./launch.jpg
```

Targets, typed IDs, URLs, and usernames still go on argv. Pipe a JSON object via
stdin for advanced structured payloads.

Feedback reports are stdin-only too:

```sh
echo "..." | social feedback bug
echo "..." | social feedback feature
```

For bugs, agents should gather safe reproduction context before submitting. For
features, agents should understand the user's job to be done, current workaround,
intent, constraints, and examples so the report is useful founder feedback.

## Install

Install with `npx skills`:

```sh
npx skills add usesocial/skill
```

For local development:

```sh
just install skill
```

Run it from the monorepo root. It refreshes the home-level Agents and Claude
skill installs from `apps/cli/plugin/skills/social`.

The repo also carries Claude and Codex plugin manifests for agents that can consume plugin directories directly.

## Prerequisites

The skill expects the `social` binary on `PATH`. If it is missing, ask the user
before installing global tools, then have them run the setup command in an
interactive terminal:

```sh
curl -fsSL https://usesocial.dev/install.sh | bash
```

Keep the skill current with `npx skills update social --global`. To update the CLI, run `social update` and then the `updateCommand` it prints; re-running the setup command above skips an installed CLI.

## Configuration

Env vars are optional — defaults point at the hosted API:

| Variable | Default | Purpose |
|---|---|---|
| `SOCIAL_API_URL` | `https://api.usesocial.dev/v1` | API base URL |
| `SOCIAL_WEB_URL` | `https://usesocial.dev` | Device-approval web URL |

For local development, point both at the URLs `just dev` serves. See `skills/social/references/setup.md` for the full setup, scope, and troubleshooting reference.
