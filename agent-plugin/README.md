# Helebor plugin (Agent Plugins 1.0)

One package for Cursor (the same files also load in other hosts that read Agent Plugins 1.0). It connects the agent to your Helebor co-agent at helebor.ai and adds the `helebor` skill, which tells the agent how to brief the co-agent, follow up, show disagreements between documents to you, and quote the sources it returns.

- `plugin.json` and `mcp.json`: the portable Agent Plugins 1.0 manifest and server entry, read by Cursor and other Agent Plugins 1.0 hosts.
- `.cursor-plugin/plugin.json`: the Cursor plugin manifest, for the Cursor Marketplace. It points at the same skill and `mcp.json`.
- `skills/helebor/SKILL.md`: the skill.

The server entry carries no key. The client signs you in when it first connects. To use a co-agent key instead, see the plugins README one folder up.

Data: the agent sends your requests, and any material you ask it to hand over, to your Helebor co-agent. The plugin stores nothing.
