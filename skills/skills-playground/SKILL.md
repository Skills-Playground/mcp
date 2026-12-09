---
name: skills-playground
description: Find, load, install, publish and promote shared agent skills with Skills Playground. Use when the user wants to connect the Skills Playground MCP connector or CLI, search the skills library, load a skill such as @curated/grill-me, pin skills in skills.json, publish a skill to their namespace, or move a version through dev, staging and prod.
---

# Skills Playground

Skills Playground is a shared library for agent skills. Teams don't want to merge their skills into one monorepo, where two teams' deploy skills clash over the same folder name, and they don't want to edit a shared skill, because the change lands on everyone else's next run. Skills Playground avoids both: every skill lives in an owner namespace (`@you/deploy`, `@payments/deploy`), and every publish is a new immutable version that moves from dev to staging to prod only when someone chooses to promote it.

- MCP endpoint: `https://mcp.skillsplayground.com/mcp` (Streamable HTTP, OAuth sign-in in the browser with Google or an email magic link)
- Web app: https://app.skillsplayground.com
- Public catalog: https://skillsplayground.com/skills
- Docs: https://skillsplayground.com/docs

## What counts as a skill

A skill is the whole folder, not only `SKILL.md`:

```
my-skill/
  SKILL.md          required: frontmatter with name and description
  scripts/          optional: code the skill runs
  references/       optional: docs the agent reads when needed
  assets/           optional: templates and data
  evals.yaml        optional: eval cases that gate promotion
```

When you load or install a skill, you get the whole folder. When you publish, publish the whole folder.

## Rules

- Never ask the user to paste API tokens or credentials into chat, and never put them in source code or MCP config. MCP sign-in happens in the browser.
- Ask before publishing, promoting, rolling back, sharing with a team or deleting anything. Say which namespace and channel will change.
- Publishing creates a new version. It does not move prod. Never promote to prod as a side effect of saving an edit.
- Do not delete on vague requests like "clean up my skills". Ask which skills, then confirm.
- Never move or delete the user's local skill files without asking.

## 1. Connect

If the Skills Playground tools are not available, help the user add the connector. Pick the snippet for their client:

| Client | Setup |
|---|---|
| Claude Code | `claude mcp add --transport http skills-playground https://mcp.skillsplayground.com/mcp` |
| Cursor | `.cursor/mcp.json`: `{"mcpServers":{"skills-playground":{"url":"https://mcp.skillsplayground.com/mcp"}}}` |
| Codex | `~/.codex/config.toml`: `[mcp_servers.skills-playground]` then `url = "https://mcp.skillsplayground.com/mcp"` |
| Claude.ai / Claude Desktop | Customize, Connectors, Add custom connector, paste the URL |
| VS Code | `.vscode/mcp.json`: `{"servers":{"skills-playground":{"type":"http","url":"https://mcp.skillsplayground.com/mcp"}}}` |

Then the client opens a browser for OAuth. Wait for the user to finish signing in. If the tools still don't show, suggest a restart. A 401 before sign-in is expected: it carries the OAuth challenge.

Tools (11): `list_skills`, `search_skills`, `describe_skill`, `read_skill`, `publish_skill`, `promote_skill`, `submit_eval_results`, `list_teams`, `skill_usage`, `report_papercut`, `delete_skill`.

## 2. Search

Use `search_skills` with task words, for example "code review", "postgres migration" or "release notes". Name matches rank first. Results show namespace, name, description, latest version and channels.

- Use `list_skills` to list what this connection can see, optionally filtered by `namespace`.
- Use `list_teams` to see the user's personal namespace and the teams they belong to.

Show the user the top matches with their `@namespace/name` and ask which one to use if it isn't obvious.

## 3. Load

Skill URIs look like `skill://@namespace/name@prod` or `skill://@namespace/name@1.2.0`.

1. `describe_skill` with the URI: metadata, versions, and which version each channel points at.
2. `read_skill` with the URI: loads `SKILL.md`, scripts and references. Follow the skill for the task.

Prefer the channel or version the user asked for. If they didn't say, use `@prod`.

## 4. Install into a repo (CLI, optional)

The connector is enough to use skills. Use the CLI when the user wants skills written into a repo and pinned in `skills.json`.

```bash
# npm package @skills-playground/cli (coming 12 Dec 2026); until then use the hosted tarball:
npm install -g https://app.skillsplayground.com/cli/skills-playground-cli.tgz

skills search "pull request"                        # no account needed for public skills
skills install @skillsplayground/pr-description     # writes the skill folder for this project's agent
skills install @curated/grill-me --channel prod --agent claude
skills pin @curated/grill-me 1.0.0                  # exact version in skills.json
skills sync                                         # install everything skills.json lists
```

`skills install` writes `.claude/skills/`, `.cursor/skills/` or `.agents/skills/`. The folder name is the namespace without `@`, then `--`, then the skill name, so `@payments/deploy` lands in `.claude/skills/payments--deploy/`.

`skills.json` is the list of skills a repo depends on. Commit it so everyone who clones the repo gets the same set:

```json
{
  "version": "1.0",
  "agents": ["claude", "cursor"],
  "skills": [
    { "namespace": "@payments", "name": "deploy", "version": "2.3.1", "pinned": true },
    { "namespace": "@payments", "name": "review", "channel": "prod" }
  ]
}
```

An entry with `version` stays on that exact version. An entry with `channel` follows the channel. Nobody's setup changes unless they choose to move.

To find copies of the same skill that drifted across repos, run `skills drift ~/code` (read-only, no account).

## 5. Publish

Before publishing, confirm with the user: the namespace, the version and the visibility.

Visibility is `me` (only the user), `group` (the team that owns the namespace) or `everyone` (public).

**Over MCP:** call `publish_skill` with the skill folder contents. New versions are immutable, so a version number can't be reused.

**With the CLI:**

```bash
skills login                                   # browser sign-in, stores a token locally
skills publish ./my-skill --version 1.0.0 --visibility me
skills publish ./my-skill --version 1.1.0 --namespace @my-team
```

`SKILL.md` needs `name` and `description` in its frontmatter. Names are lowercase kebab-case.

## 6. Promote and roll back

Release channels move in order: dev, then staging, then prod. Skipping a step returns "Promote in order".

```bash
skills promote @you/my-skill 1.1.0 dev
skills promote @you/my-skill 1.1.0 staging
skills promote @you/my-skill 1.1.0 prod
skills rollback @you/my-skill prod             # undo a bad release
```

Over MCP, use `promote_skill`. If the version ships `evals.yaml`, its newest eval suite must pass before promotion, and it must cover every case. Run `skills eval ./my-skill --version 1.1.0 --runner anthropic` to run and upload a suite, or upload results with `submit_eval_results`. On a team namespace, only the owner or an admin can promote to prod.

## 7. Check usage

`skill_usage` (or `skills usage @my-team`) shows uses per skill and version, and which skills nobody used. Add `--unused` on the CLI for skills nobody used in 30 days. Telemetry records that a skill version ran, for how long and whether it failed. It never records prompts or file contents.

## Forks

If the user wants their own copy of a shared skill without changing it for others, use `skills fork @namespace/name --as <name>`. The fork lives in their namespace. Later upstream versions do not flow into it.

## Self-hosting

Most teams use the hosted registry. Self-hosting with a single Docker image is available on request: write to info@skillsplayground.com.
