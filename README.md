# Epsimo AI agent skills

This repository is the index of the agent skills maintained by [Epsimo AI](https://epsimoai.com). Each skill lives in its own repository under [github.com/epsimoai](https://github.com/epsimoai) and follows the Agent Skills layout (`skills/<name>/SKILL.md`). For Claude Code, this repository is also a plugin marketplace named `epsimoai`.

## Skills

| Skill | App | What it does | Install with `npx skills` | Install in Claude Code | Credentials |
| --- | --- | --- | --- | --- | --- |
| [leadgenius-cli](https://github.com/epsimoai/leadgenius-cli) | [LeadGenius](https://app.leadgenius.app) | Manage leads, enrichment, AI scoring and campaigns with the `lgp` command line | `npx skills add epsimoai/leadgenius-cli` | `/plugin install leadgenius-cli@epsimoai` | `LGP_API_KEY` |
| [leadgenius-api](https://github.com/epsimoai/leadgenius-api) | [LeadGenius](https://app.leadgenius.app) | Call the LeadGenius REST API for clients, leads, companies and enrichment | `npx skills add epsimoai/leadgenius-api` | `/plugin install leadgenius-api@epsimoai` | `LGP_API_KEY` and `LGP_USER_ID`, or sign in with your account |
| [leadgenius-hubspot](https://github.com/epsimoai/leadgenius-hubspot) | [LeadGenius](https://app.leadgenius.app) and HubSpot | Import and sync LeadGenius leads and companies into HubSpot | `npx skills add epsimoai/leadgenius-hubspot` | `/plugin install leadgenius-hubspot@epsimoai` | `LGP_API_KEY`, `HUBSPOT_ACCESS_TOKEN` |
| [leadgenius-salesforce](https://github.com/epsimoai/leadgenius-salesforce) | [LeadGenius](https://app.leadgenius.app) and Salesforce | Import a LeadGenius CSV export into Salesforce with custom AI fields | `npx skills add epsimoai/leadgenius-salesforce` | `/plugin install leadgenius-salesforce@epsimoai` | `SALESFORCE_CONSUMER_KEY`, `SALESFORCE_CONSUMER_SECRET`, `SALESFORCE_USERNAME`, `SALESFORCE_PASSWORD`, `SALESFORCE_SECURITY_TOKEN` |
| [contentgenius](https://github.com/epsimoai/contentgenius) | [ContentGenius](https://app.cgenius.app) | Create blogs, social posts, proposals and videos, and publish content | `npx skills add epsimoai/contentgenius` | `/plugin install contentgenius@epsimoai` | `CGENIUS_EPSIMO_TOKEN`, `CGENIUS_ASSISTANT_ID` |
| [epsimo-agents](https://github.com/epsimoai/epsimo-agents) | [EpsimoAgents](https://chat2.epsimoagents.com/login) | Manage agents, projects, threads and the Virtual Database with the `epsimo` CLI and Python SDK | `npx skills add epsimoai/epsimo-agents` | `/plugin install epsimo-agents@epsimoai` | `EPSIMO_API_KEY`, or `EPSIMO_EMAIL` and `EPSIMO_PASSWORD` |
| [epsimo-company-data](https://github.com/epsimoai/epsimo-company-data) | [epsimo.org API Bridge](https://tools.epsimo.org) | Search French companies, enrich websites, find professional emails, run the Epsimo Apify actors | `npx skills add epsimoai/epsimo-company-data` | `/plugin install epsimo-company-data@epsimoai` | `EPSIMO_DATA_API_KEY` (optional `APIFY_TOKEN`) |
| [ahok-memory](https://github.com/epsimoai/ahok-memory) | [ahok.io](https://ahok.io) | Long-term memory for agents: store and recall facts and preferences | `npx skills add epsimoai/ahok-memory` | `/plugin install ahok-memory@epsimoai` | `AHOK_API_KEY` |

Each skill's README explains where to get its credentials. One LeadGenius account also signs in to ContentGenius. New LeadGenius accounts get 100 credits after the one-click setup, and new EpsimoAgents accounts get 100 threads. Keep keys out of chats, prompts and commits.

## Install

Replace `<name>` with a skill name from the table. `npx skills` needs Node.js 22.20 or later.

### Claude Code

Add this marketplace once, then install the plugins you want. In a Claude Code session:

```
/plugin marketplace add epsimoai/marketplace
/plugin install <name>@epsimoai
```

From a terminal, the same steps are `claude plugin marketplace add epsimoai/marketplace` and `claude plugin install <name>@epsimoai`. A plugin's skill runs as `/<name>:<name>`.

Or install a skill as a personal skill in `~/.claude/skills/<name>/` (drop `-g` for the project folder `.claude/skills/<name>/`):

```bash
npx skills add epsimoai/<name> -a claude-code -g
```

### Claude.ai and Claude Desktop

Build a ZIP that contains the skill folder, not loose files:

```bash
git clone https://github.com/epsimoai/<name>
cd <name>/skills && zip -r <name>.zip <name>
```

In Claude, open Customize > Skills and upload `<name>.zip`. Skills need "Code execution and file creation" turned on in Settings > Capabilities. For a skill to call its app's API, also allow network egress (on Team and Enterprise plans, an owner controls the allowed domains).

### Kiro

```bash
npx skills add epsimoai/<name> -a kiro-cli
```

This installs into `.kiro/skills/<name>/` (with `-g`, `~/.kiro/skills/<name>/`). In the Kiro IDE you can instead open the Agent Steering & Skills panel, choose + > Import a skill > Import skill from a repository URL, and paste `https://github.com/epsimoai/<name>/tree/main/skills/<name>`.

### Cursor

```bash
npx skills add epsimoai/<name> -a cursor
```

This installs into `.agents/skills/<name>/` (with `-g`, `~/.cursor/skills/<name>/`). Invoke the skill with `/` in Agent chat.

### OpenAI Codex

```bash
npx skills add epsimoai/<name> -a codex
```

This installs into `.agents/skills/<name>/` (with `-g`, `~/.agents/skills/<name>/`). In Codex you can also ask `$skill-installer` to install `https://github.com/epsimoai/<name>/tree/main/skills/<name>`. Invoke the skill with `$<name>` or `/skills`.

### Any agent that supports Agent Skills

Run `npx skills add epsimoai/<name>` and pick your agent, or copy the `skills/<name>/` folder of the skill's repository into the agent's skills folder. See the [skills CLI agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) for supported agents and their paths.

Only Claude Code installs from this marketplace. Every other agent installs each skill from its own repository, one `npx skills add epsimoai/<name>` per skill.

## License

Each skill carries its own license: MIT, except ahok-memory (Apache-2.0).
