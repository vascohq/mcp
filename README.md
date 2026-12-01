# Vasco

**The GTM brain for AI agents.**

Vasco is the GTM brain for AI agents: the revenue context layer that lets go-to-market agents run in production. It connects the systems that already hold your revenue context, and gives them one schema, one set of identities, and one set of definitions. This repository packages Vasco's MCP as a plugin for Google Antigravity, Claude Code, and OpenAI Codex.

## Why Vasco

Why not connect each tool to your agent on its own? Agents reason well on what they can read, and each tool only knows itself. An agent cannot know what an SQL means at your company. It cannot know that a Stripe customer and a HubSpot company are the same account. It cannot know your target for the quarter, or that the last four deals with this pattern were lost. None of that lives in your raw data, so no model will infer it. With separate connectors, the agent guesses again on every question, and a confident guess is not a correct answer.

Vasco holds it. Identities are resolved, so one account is one account. Definitions are authored by you, so a metric means the same thing every time. The plan is loaded, so every number arrives with its target and its variance. Outcomes are tagged, so today's deal is compared against the ones that already closed.

Vasco's MCP hands all four to your agent. Every metric carries a source and a definition you wrote, and the agent can trace a number back to the signal that moved it. Ask how the quarter is pacing against plan, what sits in the pipeline by motion, which ideal customer profiles convert, or what came up on an account's calls. Your agent can also update your ICPs, your source mappings, and your go-to-market team model, and it asks you to confirm each change. You stay the author. The agent reasons on what you defined, not on what it inferred.

## Install

### Google Antigravity

Install from the Antigravity Marketplace, or via the CLI:

```bash
agy plugin install https://github.com/vascohq/mcp
```

Sign in with your Vasco account when prompted the first time you use a Vasco tool. Enable, disable, or uninstall the plugin anytime from the Antigravity Customizations page.

### Claude Code

Add the Vasco plugin marketplace and install the plugin:

```bash
claude plugin marketplace add vascohq/mcp
claude plugin install vasco@vasco
```

When you first run a Vasco tool, Claude Code opens your browser to sign in with your Vasco account. Vasco is also available directly in the Claude marketplace.

### OpenAI Codex

Install the plugin from this repository in Codex (via the Plugins menu or your local marketplace configuration pointing to `https://github.com/vascohq/mcp`), then sign in with your Vasco account when prompted.

## Prompts to try

- "Where are we off plan this quarter, and which funnel stage is causing it?"
- "Why are we losing ICP deals this quarter, backed by call evidence?"
- "Which closing deals carry the same call risks as our recent losses?"

## What is in this repo

- `plugin.json` and `mcp_config.json`: Google Antigravity plugin manifest and MCP server config (`https://mcp.vasco.app/mcp`)
- `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`: Claude Code plugin and marketplace manifests
- `.codex-plugin/plugin.json` and `.agents/plugins/marketplace.json`: OpenAI Codex plugin and marketplace manifests
- `mcp/http.json`: Shared MCP server definition (`https://mcp.vasco.app/mcp`) used by Claude Code and Codex
- `assets/`: Vasco icons (`logo.svg`, `logo.png`, `composer-icon.png`)
