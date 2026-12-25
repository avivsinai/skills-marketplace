# Skills Marketplace

[![Validate](https://github.com/avivsinai/skills-marketplace/actions/workflows/validate.yml/badge.svg)](https://github.com/avivsinai/skills-marketplace/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Central plugin marketplace for **Claude Code** and **Codex** projects developed and maintained by Aviv Sinai. This repo is a registry plus generated distribution artifacts. Plugin source stays in the child repos.

This marketplace does not accept third-party plugin listings.

> **Cross-platform?** These skills work with Claude Code, Codex CLI, Copilot, Cursor, Windsurf, and more.
>
> **Via [skild.sh](https://skild.sh)** (registry-based):
> ```bash
> npx skild install @avivsinai/amq-cli
> npx skild install @avivsinai/langfuse
> npx skild install @avivsinai/sabx
> npx skild install @avivsinai/bkt
> npx skild install @avivsinai/jk
> ```
>
> **Via [skills.sh](https://skills.sh)** (GitHub-based):
> ```bash
> npx skills add avivsinai/agent-message-queue
> npx skills add avivsinai/langfuse-mcp
> npx skills add avivsinai/sabx
> npx skills add avivsinai/bitbucket-cli
> npx skills add avivsinai/jenkins-cli
> npx skills add avivsinai/shaon
> ```

## Installation (Claude Code)

```bash
# Add marketplace (one-time)
/plugin marketplace add avivsinai/skills-marketplace

# Install plugins
/plugin install amq-cli@avivsinai-marketplace
/plugin install amq-spec@avivsinai-marketplace
/plugin install amq-board@avivsinai-marketplace
/plugin install langfuse@avivsinai-marketplace
/plugin install sabx@avivsinai-marketplace
/plugin install bkt@avivsinai-marketplace
/plugin install jk@avivsinai-marketplace
/plugin install skill-authoring@avivsinai-marketplace
/plugin install yoetz@avivsinai-marketplace
/plugin install shaon@avivsinai-marketplace
/plugin install finding-unknowns@avivsinai-marketplace
/plugin install snagline@avivsinai-marketplace
```

## Available Plugins

| Plugin | Description | Source |
|--------|-------------|--------|
| `amq-cli` | Agent Message Queue - atomic Maildir-style message delivery with co-op mode | [agent-message-queue](https://github.com/avivsinai/agent-message-queue) |
| `amq-spec` | Design workflow for two agents: research in parallel, then converge on one spec via AMQ | [agent-message-queue](https://github.com/avivsinai/agent-message-queue) |
| `amq-board` | Opt-in Claude Code `/board` side panel with fleet counts, source status, and age | [agent-message-queue](https://github.com/avivsinai/agent-message-queue/tree/main/plugins/amq-board) |
| `langfuse` | Langfuse observability - query traces, debug exceptions, analyze sessions, manage prompts | [langfuse-mcp](https://github.com/avivsinai/langfuse-mcp) |
| `sabx` | SABnzbd CLI - control downloads, queues, RSS feeds, and automation | [sabx](https://github.com/avivsinai/sabx) |
| `bkt` | Bitbucket CLI - manage repos, PRs, branches, issues, webhooks, pipelines (DC & Cloud) | [bitbucket-cli](https://github.com/avivsinai/bitbucket-cli) |
| `jk` | Jenkins CLI - manage jobs, pipelines, runs, logs, artifacts, credentials, nodes | [jenkins-cli](https://github.com/avivsinai/jenkins-cli) |
| `skill-authoring` | Author and evaluate agent skills | [skill-authoring](https://github.com/avivsinai/skill-authoring) |
| `yoetz` | LLM council, bundler, and multimodal gateway for coding agents | [yoetz](https://github.com/avivsinai/yoetz) |
| `shaon` | Personal Hilan attendance, payslips, salary, and related self-service automation | [shaon](https://github.com/avivsinai/shaon) |
| `finding-unknowns` | Find and resolve your unknowns before, during, and after implementation | [finding-unknowns](https://github.com/avivsinai/finding-unknowns) |
| `snagline` | Operate within the trust boundary of a Snagline support fabric | [snagline](https://github.com/avivsinai/snagline) |

Plugins are pinned by the registry to a default branch plus an exact commit SHA. Claude Code and Codex artifacts are generated from those pins so installs are reproducible. A new pin does not always reach an existing Claude Code install: when a plugin sets `version` in its own `plugin.json`, `claude plugin update` delivers changes only when that version changes, usually at a release. Without that field, the pinned commit is the version.

Registry entries marked `"private": true` have a private source repo. They are not listed above, need access to that repo to install, and are never bundled under `plugins/`.

## Architecture

This marketplace is **registry-first**. `registry/plugins.json` is the only file you edit by hand; everything else is generated from it.

```
skills-marketplace/
├── registry/
│   └── plugins.json              # Source of truth: plugin metadata, pins, sync policy
├── .claude-plugin/
│   └── marketplace.json          # Generated Claude Code marketplace catalog
├── .agents/plugins/
│   └── marketplace.json          # Generated Codex marketplace catalog
├── plugins/
│   └── <plugin>/...              # Generated Codex plugin bundles pinned to registry refs
└── scripts/
    ├── generate-manifests.py     # Regenerates all derived artifacts
    └── sync-releases.py          # Updates main-mode plugins from default-branch HEADs

# Plugins live in their own repos:
agent-message-queue/
├── .claude-plugin/
│   └── plugin.json               # Claude Code plugin manifest
├── .codex-plugin/
│   └── plugin.json               # Codex plugin manifest
└── skills/
    └── ...                       # Shared skill payload
```

For Claude Code, the generated marketplace catalog points directly at pinned GitHub refs. For Codex, the repo also carries generated local bundles under `plugins/`.

## Auto-Sync

- Main-mode plugins in `registry/plugins.json` are checked by `.github/workflows/sync-releases.yml`.
- Some child repos dispatch `plugin-update` events on default-branch pushes. The workflow also runs weekly and on manual request. Each run syncs all main-mode plugins.
- When a repo HEAD changes, the workflow updates `registry/plugins.json`, regenerates manifests, and opens a pull request that is squash-merged automatically when the required checks pass.
- Plugins with `sync.mode: "manual"` stay pinned until someone updates the registry explicitly.

## Marketplace Scope

This marketplace distributes plugins developed and maintained by Aviv Sinai. Third-party plugin listings are not accepted. Contributions to an existing plugin should be made in that plugin's source repository.

## Standards

All plugins follow the [Agent Skills specification](https://agentskills.io/specification), ensuring compatibility with:
- Claude Code
- Codex CLI
- Other Agent Skills-compatible tools

## License

MIT
