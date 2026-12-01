# Vasco

**The GTM brain for AI agents.**

Vasco is the GTM brain for AI agents: the revenue context layer that lets go-to-market agents run in production. It connects the systems that already hold your revenue context, and gives them one schema, one set of identities, and one set of definitions. This plugin opens that context to Antigravity through Vasco's MCP.

## Why Vasco

Why not connect each tool to Antigravity on its own? Antigravity reasons well on what it can read, and each tool only knows itself. Antigravity cannot know what an SQL means at your company. It cannot know that a Stripe customer and a HubSpot company are the same account. It cannot know your target for the quarter, or that the last four deals with this pattern were lost. None of that lives in your raw data, so no model will infer it. With separate connectors, Antigravity guesses again on every question, and a confident guess is not a correct answer.

Vasco holds it. Identities are resolved, so one account is one account. Definitions are authored by you, so a metric means the same thing every time. The plan is loaded, so every number arrives with its target and its variance. Outcomes are tagged, so today's deal is compared against the ones that already closed.

This plugin hands all four to Antigravity. Every metric carries a source and a definition you wrote, and Antigravity can trace a number back to the signal that moved it. Ask how the quarter is pacing against plan, what sits in the pipeline by motion, which ideal customer profiles convert, or what came up on an account's calls. Antigravity can also update your ICPs, your source mappings, and your go-to-market team model, and it asks you to confirm each change. You stay the author. Antigravity reasons on what you defined, not on what it inferred.

## Getting started

Install from the Antigravity Marketplace or via the CLI:

```bash
agy plugin install https://github.com/vascohq/antigravity-plugin
```

Sign in with your Vasco account when prompted the first time you use a Vasco tool. Enable, disable, or uninstall this plugin anytime from the Antigravity Customizations page.
