# ACE for Grok Build

**ACE is the agentic stock market search engine: research any theme, find its niche players and walk the supply chain, all sourced directly from annual reports.**

ACE reads the annual reports of listed companies in full and turns each one into structured facts: what the company does, how it earns and the share of revenue of each activity, who it sells to, where it sells and operates, and who its customers, suppliers, partners and competitors are. This plugin connects Grok Build to ACE's hosted MCP server and adds one skill that teaches the agent how to work with it.

## What is in the plugin

- `.mcp.json`: one remote MCP server, `https://api.acemarketmap.com/mcp` (Streamable HTTP, OAuth with dynamic client registration). This is the only network endpoint the plugin calls.
- `skills/ace/SKILL.md`: how to work with ACE: read its manual first, which tool answers which question, and the rules for every answer.
- `.grok-plugin/plugin.json` and `assets/logo.png`: the manifest and the logo.

There is no code, no hook, no command and no local process. Nothing is installed on your computer and nothing is run on it.

## Sign-in and data

- You sign in with a Google account in the browser, the first time ACE is used. No API key or secret is stored in the plugin.
- Your questions (themes, company names, filters) are sent to `api.acemarketmap.com`. The Google sign-in gives ACE your basic profile: name, email address and picture.
- All nine tools are read-only: `guide`, `engine_info`, `lookup_companies`, `cast`, `revenue_total`, `fetch_companies`, `fetch_notes`, `search_notes`, `similar_companies`. Nothing is written, sent, deleted or spent.

## What to ask

- "Which listed companies are part of physical AI: humanoid robots, autonomous machines and the chips that run them?"
- "Walk the AI data center supply chain: who supplies Nvidia, and who builds the racks, power and cooling around its chips?"
- "How does Tesla earn its revenue, and which customers and suppliers does it depend on?"

## Licence

MIT, see `LICENSE`. ACE itself, the service at `api.acemarketmap.com`, is not open source.

## Good to know

ACE gives information taken from public annual reports. It is not investment advice, and it may contain errors or be out of date. Privacy policy: https://www.acemarketmap.com/privacy/ . Terms of use: https://www.acemarketmap.com/terms/ . Contact: info@acemarketmap.com .
