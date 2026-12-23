# Putcode agent plugin

Your code snippet library. Save the HTML, CSS and JS you build with any agent, each with a live preview, then find, fork and reuse it from any agent, harness or app that speaks MCP.

Ask:

> Save this button to Putcode

> Find a pricing table on Putcode I can start from

Snippets are private drafts until you publish them, as unlisted (link only) or public. You can group them into collections, add usage notes, and share a library with your team.

Sign in with email or Google the first time you're asked. Pricing: https://putcode.dev/pricing

## Install in Claude

Claude Code:

```
/plugin install putcode --marketplace putcodedotdev/agent-plugin
```

On Claude Code before 2.1.275, add the marketplace first:

```
/plugin marketplace add putcodedotdev/agent-plugin
/plugin install putcode@putcode
```

claude.ai and the Claude desktop app: Customize → Plugins → Add marketplace, then enter `putcodedotdev/agent-plugin`.

## What's in here

The Putcode MCP connector (`https://putcode.dev/mcp`) and a skill that teaches the assistant how to find, reuse, save, edit and organize snippets in your library.

Agent Plugins hosts (ChatGPT, Codex and others) read `plugin.json` and `mcp.json`. Claude (claude.ai, Cowork, Claude Code) uses the `claude` folder, which has its own manifest, MCP config and a copy of the skill. Any other agent or harness can connect straight to `https://putcode.dev/mcp`; setup for each one is at https://putcode.dev/docs/mcp.

## Data

The plugin sends the snippets you ask it to save to Putcode through putcode.dev. Snippets stay private unless you publish them. Privacy policy: https://putcode.dev/privacy

Support: support@putcode.dev
