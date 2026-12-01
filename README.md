<p align="center">
  <a href="https://vasco.app">
    <img src="assets/logo.svg" alt="Vasco" width="84" height="84" />
  </a>
</p>

<h1 align="center">Vasco MCP and Plugins</h1>

<p align="center">
  <strong>The GTM brain for AI agents.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/repo_license-MIT-blue.svg" alt="Repo License: MIT" /></a>
  <a href="#installation"><img src="https://img.shields.io/badge/works_with-Claude%20%7C%20Codex%20%26%20ChatGPT%20%7C%20Antigravity-172247" alt="Works with Claude, Codex and ChatGPT, Antigravity" /></a>
  <a href="https://vasco.app"><img src="https://img.shields.io/badge/vasco.app-GTM%20Brain-172247" alt="Vasco" /></a>
</p>

The canonical home for **Vasco's MCP** and its agent plugin packaging. Connect Claude and Claude Code, OpenAI Codex and ChatGPT, and Google Antigravity to your Vasco revenue context layer in one step.

**Vasco is the GTM brain for AI agents.** It connects the systems that already hold your revenue context (CRM, billing, and calls) and gives them one schema, one set of identities, and one set of definitions.

## Quickstart

- **Claude / Claude Code:** Install directly from the [Claude Directory](https://claude.ai/directory/vasco) (recommended, syncs across claude.ai, Claude desktop, and Claude Code), or install via CLI with `claude plugin marketplace add vascohq/mcp` and `claude plugin install vasco@vasco`.
- **OpenAI Codex / ChatGPT:** Install the plugin from `https://github.com/vascohq/mcp` in Codex and sign in with your Vasco account.
- **Google Antigravity:** Install from the Antigravity Marketplace or run `agy plugin install https://github.com/vascohq/mcp`, then sign in with your Vasco account when prompted.

Then try asking:

> "Where are we off plan this quarter, and which funnel stage is causing it?"

## Why Vasco

Why not connect each tool to your agent on its own? Agents reason well on what they can read, and each tool only knows itself. An agent cannot know what an SQL means at your company. It cannot know that a Stripe customer and a HubSpot company are the same account. It cannot know your target for the quarter, or that the last four deals with this pattern were lost. None of that lives in your raw data, so no model will infer it. With separate connectors, the agent guesses again on every question, and a confident guess is not a correct answer.

Vasco holds it:

- **Identities are resolved:** one account is one account across your CRM, billing, and calls.
- **Definitions are authored by you:** a metric means the same thing every time.
- **The plan is loaded:** every number arrives with its target and its variance.
- **Outcomes are tagged:** today's deal is compared against the ones that already closed.

## What You Can Do

### Query your GTM brain

| Tool | What it unlocks |
| :--- | :--- |
| `query_metric_engine` | Quantitative revenue, pipeline, and funnel metrics (ARR/MRR, deals, conversion rates, activity counts) broken down by motion, channel, rep, account, or custom dimension, with your plan targets beside every number. |
| `query_context_graph` | AI-extracted qualitative signals from calls and emails (pain points, deal risks, champions, competitors, buying criteria, next steps) linked to resolved accounts and deal outcomes. |
| `query_icp_metrics` & `query_icp_accounts` | Evaluate your Ideal Customer Profiles against real pipeline and win rates, with account-level receipts. |
| `query_sql` & `launch_batch_inference` | Run ad-hoc SQL over your unified revenue data and answer tables of prompts in one batch. |

### Build and maintain your GTM brain

Vasco's MCP includes a full suite of tools to build, audit, and maintain your revenue context: ICPs, custom dimensions, funnel stages, motions, channels, source mappings, account resolution, team and quota models, and GTM data integrity checks. Your agent asks you to confirm each change, so you stay the author.

### Deploy your GTM brain

Turn your revenue context into autonomous workflows right from your agent:

- **Agents and skills:** create, configure, and manage Vasco agents, skills, and tool grants.
- **Scheduled tasks and digests:** set up automated daily and weekly digests (for example in Slack) so your team gets pacing updates, pipeline alerts, and risk summaries on a schedule.
- **Pages and workflow runs:** publish shared pages and inspect recent workflow runs.

## Usage

Once installed, just ask your agent:

```text
Where are we off plan this quarter, and which funnel stage is causing it?
Why are we losing ICP deals this quarter, backed by call evidence?
Which closing deals carry the same call risks as our recent losses?
Show pipeline by motion against target for this quarter
Set up a weekly Monday morning pacing digest in Slack
```

## Installation

### Claude / Claude Code

The preferred way is to install Vasco directly from the [Claude Directory](https://claude.ai/directory/vasco). Once connected in claude.ai or the Claude desktop app, it syncs automatically to Claude Code sessions signed into the same account.

To install directly from this repository in Claude Code CLI instead:

```bash
claude plugin marketplace add vascohq/mcp
claude plugin install vasco@vasco
```

### OpenAI Codex / ChatGPT

Install the plugin from this repository in Codex (via the Plugins menu or your marketplace configuration pointing to `https://github.com/vascohq/mcp`), then sign in with your Vasco account when prompted.

### Google Antigravity

Install from **Customizations > Marketplace > Vasco** in Antigravity, or via the CLI from this repository:

```bash
agy plugin install https://github.com/vascohq/mcp
agy plugin list
```

Sign in with your Vasco account when prompted the first time you use a Vasco tool. Enable, disable, or uninstall the plugin anytime from the Antigravity Customizations page.

## What Lives Here

| Path | Purpose |
| :--- | :--- |
| `.claude-plugin/` | Claude Code plugin and marketplace manifests. |
| `.codex-plugin/` | OpenAI Codex plugin manifest. |
| `.agents/plugins/` | OpenAI Codex marketplace manifest. |
| `mcp/http.json` | Shared MCP server definition (`https://mcp.vasco.app/mcp`) used by Claude Code and Codex. |
| `plugin.json` | Google Antigravity plugin manifest. |
| `mcp_config.json` | Google Antigravity MCP server configuration (`https://mcp.vasco.app/mcp`). |
| `assets/logo.svg` | Shared Vasco icon across plugins. |

## Data and Privacy

- **Scoped to your organization:** Vasco's MCP acts only inside the Vasco organizations you belong to and enforces your Vasco role on every call.
- **Explicit sign-in:** Your agent client handles browser sign-in with your Vasco account. No API keys or secrets are stored in this repository.
- **Confirmation on writes:** Configuration updates (such as ICPs, source mappings, and team models) ask for your confirmation before applying changes.
- **Policy:** See the [Vasco Privacy Policy](https://vasco.app/legal/privacy).

## Resources

- [Vasco](https://vasco.app)
- [Privacy Policy](https://vasco.app/legal/privacy)
- [Antigravity Plugin Documentation](https://antigravity.google/docs/build-plugins/)

## License

The plugin manifests, configuration files, and documentation in this repository are licensed under the [MIT License](LICENSE). Vasco's hosted MCP service (`https://mcp.vasco.app/mcp`), the Vasco platform, and the Vasco name and logo remain proprietary and are governed by your Vasco terms of service.
