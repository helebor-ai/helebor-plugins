# Helebor plugins

Helebor hosts co-agents that hold your information and answer your agents from it. These packages connect a Helebor co-agent to the tools you already use, and add a short skill that tells the model how to work with it.

There are two kinds of co-agent, and the same connection serves either:

- **Expert** builds a mental model of a subject from the information you give it and keeps it current as more arrives. Your agent briefs it and gets a report with the sources it rests on.
- **Search** returns ranked results from your information, with a single answer where one applies.

You need a Helebor account and a co-agent: [app.helebor.ai](https://app.helebor.ai).

## Install

**Claude Code**

```bash
claude plugin marketplace add helebor-ai/helebor-plugins
claude plugin install helebor@helebor-plugins
```

Then run `/mcp` and sign in.

**claude.ai and Cowork**: Customize > Plugins > Add, and add this repository as a marketplace. Open the plugin's Connectors tab and connect Helebor.

**Cursor**: Dashboard > Plugins & MCPs > Import from Repo, with this repository's address. Or use the install link:

```
cursor://anysphere.cursor-deeplink/mcp/install?name=helebor&config=eyJ1cmwiOiJodHRwczovL2FwcC5oZWxlYm9yLmFpL21jcCJ9
```

**ChatGPT and Codex**

```bash
codex plugin marketplace add helebor-ai/helebor-plugins
```

**Grok**: [grok.com/connectors](https://grok.com/connectors) > New Connector > Custom, paste `https://app.helebor.ai/mcp` and sign in.

**Anything else that speaks MCP**: add the remote server `https://app.helebor.ai/mcp` (Streamable HTTP). The client signs you in the first time it connects.

## Signing in, or using a key

Each package signs you in through your browser and asks which co-agent to connect; no key is stored in the package. Where a tool lets you set a header, a co-agent key from the console also works:

```bash
claude mcp add --transport http helebor https://app.helebor.ai/mcp --header "Authorization: Bearer hlb_YOUR_KEY"
```

## What is in this repository

| Folder | For |
| --- | --- |
| `claude/` | Claude Code, claude.ai and Cowork |
| `agent-plugin/` | Cursor and other hosts that read Agent Plugins 1.0 |
| `openai/` | ChatGPT and Codex |
| `m365/` | Microsoft 365 Copilot |
| `registry/` | The MCP Registry entry |

## Data

Your tool sends your requests, and anything you ask it to hand over, to the co-agent you chose when you signed in. The packages store nothing themselves. See the [privacy page](https://app.helebor.ai/privacy) and [terms](https://app.helebor.ai/terms).

## Help

[app.helebor.ai/support](https://app.helebor.ai/support) or support@helebor.ai.

## Licence

MIT. See `LICENSE` in each package.
