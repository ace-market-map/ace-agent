# ACE: explore the stock market with your AI

**ACE is the agentic stock market search engine: research any theme, find its niche players and walk the supply chain, all sourced directly from annual reports.**

ACE reads the annual reports of listed companies in full and turns each one into structured facts: what the
company does, how it earns and the share of revenue of each activity, who it sells to, where it sells and operates,
and who its customers, suppliers, partners and competitors are. You ask in your own words, in the AI you already
use, and it answers with the evidence.

- Website: https://www.acemarketmap.com
- How ACE works: https://www.acemarketmap.com/about/
- Questions and answers: https://www.acemarketmap.com/faq/

ACE is free to use today. It is read-only, and it is not investment advice.

## Connect

ACE is a remote MCP server. Sign in with Google.

```
https://api.acemarketmap.com/mcp
```

| Where | How |
|---|---|
| **Claude** | Add it from Claude's directory: https://claude.ai/directory/connectors/ace |
| **Claude Code** | `claude mcp add --transport http ace https://api.acemarketmap.com/mcp` |
| **Cursor** | Add the server address under Settings → MCP, or use the `.mcp.json` in this repository |
| **ChatGPT** | Add ACE by its server address. Steps: https://www.acemarketmap.com/connect/chatgpt/ |
| **Cline** | Remote server, Streamable HTTP, at the address above. Steps for an agent: [llms-install.md](llms-install.md) |
| **Any MCP client** | Streamable HTTP at the address above. Steps: https://www.acemarketmap.com/connect/mcp/ |

A project that should always have ACE can copy [`.mcp.json`](.mcp.json):

```json
{
  "mcpServers": {
    "ace": { "type": "http", "url": "https://api.acemarketmap.com/mcp" }
  }
}
```

For a server or a script that cannot sign in through a browser, make a personal key with `npx acemap keys create`
and send it in the header `Authorization: Bearer ace_...`.

## The command line

```
npx acemap login
npx acemap lookup Nvidia
```

The npm package is [`acemap`](https://www.npmjs.com/package/acemap). It needs Node.js 20.16 or later. More:
https://www.acemarketmap.com/connect/cli/

## The agent skill

[`skills/ace/SKILL.md`](skills/ace/SKILL.md) teaches an agent how to work with ACE: how to connect, which tool does
what, and the rules for an answer.

```
npx skills add ace-market-map/ace-agent
```

## What to ask

- "Which listed companies are part of physical AI: humanoid robots, autonomous machines and the chips that run them?"
- "Walk the AI data center supply chain: who supplies Nvidia, and who builds the racks, power and cooling around its chips?"
- "How does Tesla earn its revenue, and which customers and suppliers does it depend on?"

## What ACE gives an agent

Ten read-only tools: `guide_stock_research_manual`, `stock_engine_info_coverage_and_filter_names`,
`stock_lookup_by_ticker_isin_or_name`, `search_stocks_by_theme`,
`sum_and_screen_stock_revenue_breakdown_percentages`, `fetch_stock_profiles`, `fetch_stock_annual_report_notes`,
`search_stock_annual_report_notes`, `similar_stocks_and_peers`, `present_stock_research_page`.

## In this repository

| File | For |
|---|---|
| [`server.json`](server.json) | ACE's entry in the official MCP Registry, `com.acemarketmap/ace` |
| [`.mcp.json`](.mcp.json) | The server address, in the format MCP clients read |
| [`skills/ace/SKILL.md`](skills/ace/SKILL.md) | The agent skill |
| [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json) | The plugin description for Cursor |
| [`claude/`](claude/) | The plugin for Claude, Cowork and Claude Code: `.claude-plugin/plugin.json`, `.mcp.json` and the skill |
| [`hermes/`](hermes/) | The plugin for Hermes Agent: `plugin.json`, `mcp.json` and the skill |
| [`llms-install.md`](llms-install.md) | Install steps written for an agent (Cline and others) |
| [`gemini-extension.json`](gemini-extension.json) | The extension description for Gemini CLI: `gemini extensions install https://github.com/ace-market-map/ace-agent`, then `/mcp auth ace` |

ACE itself is a hosted service. Its source is not in this repository.

## Publisher

ACE Analytics Ltd. Support: info@acemarketmap.com · [Privacy policy](https://www.acemarketmap.com/privacy/) ·
[Terms of use](https://www.acemarketmap.com/terms/)

## Licence

The files in this repository are under the [MIT licence](LICENSE). ACE itself, the service at `api.acemarketmap.com`, is not open source.
