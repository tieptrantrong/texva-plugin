# Texva for AI assistants

Write and edit [Texva](https://texva.app) documents, figures, slides, designs and whiteboards from Claude, ChatGPT, Codex
and Antigravity. The plugin is the Texva connector (`https://texva.app/mcp/beedit`) plus the skills that teach the
assistant to use it. You sign in to Texva and choose what it may do the first time the assistant connects.

Plugin version 1.1.0. Setup with pictures: <https://texva.app/connect>.

## Claude Code

```
/plugin marketplace add tieptrantrong/texva-plugin
/plugin install texva@texva
```

## Claude (claude.ai and the desktop app)

Settings → Connectors → Add custom connector, address `https://texva.app/mcp/beedit`.

## ChatGPT

Settings → Apps and Connectors → turn on Developer mode → Create, address `https://texva.app/mcp/beedit/chatgpt`.

## Codex

```
codex plugin marketplace add tieptrantrong/texva-plugin
```

## Antigravity

Copy `plugins/texva` into Antigravity's plugins folder, then check with `agy plugin list`.

## What is here

| Path | |
|---|---|
| `plugins/texva/` | the plugin: manifests for each client, the connector address, `skills/`, `TOOLS.md` |
| `.claude-plugin/marketplace.json` | the Claude Code marketplace |
| `.agents/plugins/marketplace.json` | the Codex marketplace |

This repository is generated from Texva's own sources; changes made here are overwritten. Report a problem at
<https://texva.app/help>.
