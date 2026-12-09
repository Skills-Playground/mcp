<p align="center">
  <img src="assets/logo.png" alt="Skills Playground logo" width="96" height="96">
</p>

# Skills Playground

**Share agent skills without merge wars.**

[![Skills Playground MCP connector on Glama](https://glama.ai/mcp/connectors/com.skillsplayground/skills-playground/badges/score.svg)](https://glama.ai/mcp/connectors/com.skillsplayground/skills-playground)

Teams don't want to merge their agent skills into one monorepo, where two teams' deploy skills clash over the same folder name. And they don't want to edit a shared skill, because the change lands on everyone else's next run.

[Skills Playground](https://skillsplayground.com) is a shared library for agent skills that avoids both:

- **Namespaces.** Every skill lives under its owner (`@you/deploy`, `@payments/deploy`), so names never clash. Each team publishes from its own repo, with no monorepo PR.
- **Immutable versions and channels.** Every publish is a new version. Channels move in order from dev to staging to prod. Pin a version in `skills.json`, or follow a channel and roll back in one step. Nobody's setup changes unless they choose to move.
- **Evals before prod.** A version that ships `evals.yaml` is promoted only after its latest eval suite passes.
- **Security scan on every published version.** Checks for remote code, hidden content, credential reads, destructive commands, suspicious network calls, instruction overrides and known-vulnerable packages (OSV). See the [scan explainer](https://skillsplayground.com/skills/security).
- **Usage per skill and version.** See which skills and versions are in use. Telemetry never includes prompts or file contents, and can be exported over OpenTelemetry.

A skill is the whole folder (`SKILL.md`, `scripts/`, `references/`, `evals/`), and it works across agents: Claude Code, Cursor, Codex and others that read the Agent Skills format.

This repository holds the connector setup files, plugin manifests and an onboarding skill for the hosted Skills Playground MCP connector. It contains no platform code.

## MCP endpoint

```
https://mcp.skillsplayground.com/mcp
```

Streamable HTTP. Sign-in is OAuth 2.1 in the browser (PKCE, dynamic client registration), with Google or an email magic link. A request before sign-in gets a 401 with the OAuth challenge, and no tools are listed before sign-in. Don't put an API token in the MCP config.

Official MCP Registry name: `com.skillsplayground/skills-playground`

## Install

### Claude Code

```bash
claude mcp add --transport http skills-playground https://mcp.skillsplayground.com/mcp
```

Or install this repo as a Claude plugin, which adds the connector and the onboarding skill together:

```bash
claude plugin marketplace add Skills-Playground/mcp
claude plugin install skills-playground@skills-playground
```

### Claude.ai and Claude Desktop

Open **Customize**, then **Connectors**, then **Add custom connector**, and paste `https://mcp.skillsplayground.com/mcp` (include the `/mcp` path). Choose OAuth when asked, then finish the browser sign-in.

### Cursor

Add to `.cursor/mcp.json` in a project, or to your user MCP config:

```json
{
  "mcpServers": {
    "skills-playground": {
      "url": "https://mcp.skillsplayground.com/mcp"
    }
  }
}
```

### Codex and ChatGPT

Add to `~/.codex/config.toml` (or `.codex/config.toml` in a trusted project):

```toml
[mcp_servers.skills-playground]
url = "https://mcp.skillsplayground.com/mcp"
```

If the tools stay empty, run `codex mcp login skills-playground` and approve the grant. In ChatGPT, add `https://mcp.skillsplayground.com/mcp` as a custom connector where your plan allows custom connectors.

### VS Code

Add to `.vscode/mcp.json`, or to your user MCP config:

```json
{
  "servers": {
    "skills-playground": {
      "type": "http",
      "url": "https://mcp.skillsplayground.com/mcp"
    }
  }
}
```

After saving, start the server when VS Code asks and finish the browser sign-in.

### CLI

The `skills` CLI publishes, installs and syncs skills and manages `skills.json`.

```bash
# Coming to npm on 12 Dec 2026:
npm install -g @skills-playground/cli

# Works today, from the hosted tarball (needs Node 20 or later):
npm install -g https://app.skillsplayground.com/cli/skills-playground-cli.tgz
```

```bash
skills search "code review"                          # no account needed for public skills
skills install @skillsplayground/code-review
skills login                                         # browser sign-in
skills publish ./my-skill --version 1.0.0 --visibility me
skills promote @you/my-skill 1.0.0 prod
skills sync                                          # install everything skills.json lists
skills drift ~/code                                  # find copies of a skill that drifted (read-only)
```

`skills.json` in a repo lists the skills it depends on, pinned to a version or following a channel. Commit it, and `skills sync` gives everyone the same set.

## Tools

The connector uses search-then-load: the agent searches the library, reads a skill's description, and loads the full skill folder only when the task needs it.

| Tool | What it does |
|---|---|
| `list_skills` | Skills this connection can see, newest first |
| `search_skills` | Search by task words; returns description, tags, latest version and channels |
| `describe_skill` | Metadata, versions and channels for one skill (`skill://@namespace/name@prod`) |
| `read_skill` | Loads `SKILL.md`, scripts and references |
| `publish_skill` | Publish a new immutable version to a namespace |
| `promote_skill` | Point a channel at a version, with the same eval gate as the CLI |
| `submit_eval_results` | Upload an eval suite for a version |
| `list_teams` | Teams you belong to, including your personal namespace |
| `skill_usage` | Uses per skill and version in a namespace |
| `report_papercut` | File a short bug report to the skill owner |
| `delete_skill` | Delete a skill or one version (namespace owner, team admins or the skill's creator) |

## Onboarding skill

[`skills/skills-playground/SKILL.md`](skills/skills-playground/SKILL.md) teaches an agent to connect, search, load, install, publish and promote skills, and to ask before it publishes, promotes or deletes anything.

Install it on its own with the [skills CLI from skills.sh](https://skills.sh):

```bash
npx skills add Skills-Playground/mcp
```

## What's in this repo

```
.
├── README.md
├── server.json                    Official MCP Registry entry (com.skillsplayground/skills-playground)
├── glama.json                     Glama maintainers
├── plugin.json                    Agent Plugins manifest (OpenAI plugin package)
├── mcp.json                       Agent Plugins MCP config (Cursor-style)
├── .mcp.json                      Claude plugin MCP config
├── .claude-plugin/
│   ├── plugin.json                Claude plugin manifest
│   └── marketplace.json           Claude plugin marketplace for this repo
├── .cursor-plugin/
│   └── plugin.json                Cursor plugin manifest
├── .agents/plugins/
│   └── marketplace.json           Codex plugin marketplace for this repo
├── skills/skills-playground/
│   └── SKILL.md                   Onboarding skill
├── assets/                        Logo and icon
└── screenshots/
```

## Links

- Website: https://skillsplayground.com
- Docs: https://skillsplayground.com/docs
- MCP connector docs: https://skillsplayground.com/docs/mcp
- Client setup: https://skillsplayground.com/docs/clients
- Public skills: https://skillsplayground.com/skills
- Web app: https://app.skillsplayground.com
- Glama: [Skills Playground MCP connector](https://glama.ai/mcp/connectors/com.skillsplayground/skills-playground)

<p>
  <img src="screenshots/home.png" alt="Skills Playground homepage" width="720">
</p>

## Hosted and self-hosting

Most teams use the hosted registry. Self-hosting with a single Docker image is available on request.

## Support

Questions, bugs and self-hosting requests: [info@skillsplayground.com](mailto:info@skillsplayground.com)
