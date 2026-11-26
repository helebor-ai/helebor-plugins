# Helebor for Claude

Helebor hosts co-agents for your team's information: an Expert co-agent knows the subject your information covers inside and out and keeps up as new information arrives; a Search co-agent returns ranked results, with a single answer where one applies. This plugin connects Claude to your Helebor co-agent and adds a skill that tells Claude how to work with it: brief the co-agent with the outcome you want, follow up in the same conversation, show disagreements between documents to you rather than settling them, and quote the sources it returns.

## Use it

1. Install the plugin. In Claude Code: `claude plugin marketplace add helebor-ai/helebor-plugins` and then `claude plugin install helebor@helebor-plugins`. On claude.ai or in Cowork: **Customize > Plugins > Add**, then add the marketplace or upload this folder as a zip.
2. Connect the Helebor connector. In Claude Code run `/mcp` and sign in. On claude.ai or in Cowork, open the plugin's **Connectors** tab and connect it.
3. Ask Claude about your information, for example: "Ask Helebor which harbour berths changed tariff class this season, with the notices that changed them."

To use a co-agent key instead of signing in, see the key route in the plugins README one folder up.

## Data

Claude sends your requests, and any material you ask it to hand over, to your Helebor co-agent at helebor.ai. Helebor answers from the information you have given that co-agent. The plugin itself stores nothing.
