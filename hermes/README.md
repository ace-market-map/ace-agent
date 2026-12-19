# ACE for Hermes Agent

**ACE is the agentic stock market search engine: research any theme, find its niche players and walk the supply chain, all sourced directly from annual reports.**

ACE reads the annual reports of listed companies in full and turns each one into structured facts: what the company does, how it earns and the share of revenue of each activity, who it sells to, where it sells and operates, and who its customers, suppliers, partners and competitors are. This plugin connects Hermes to ACE's hosted MCP server and adds one skill that teaches the agent how to work with it.

It is a portable [Agent Plugins](https://agent-plugins.org) v1 package: `plugin.json`, `mcp.json` (the hosted server at `https://api.acemarketmap.com/mcp`, Streamable HTTP) and `skills/ace/`. There is no plugin code and no API key. You sign in with a Google account in the browser.

## Install

```bash
hermes plugins install ace
hermes plugins enable ace
```

Then add the server with OAuth to `~/.hermes/config.yaml` and sign in:

```yaml
mcp_servers:
  ace:
    url: "https://api.acemarketmap.com/mcp"
    auth: oauth
```

```bash
hermes mcp login ace
```

## What to ask

- "Which listed companies are part of physical AI: humanoid robots, autonomous machines and the chips that run them?"
- "Walk the AI data center supply chain: who supplies Nvidia, and who builds the racks, power and cooling around its chips?"
- "How does Tesla earn its revenue, and which customers and suppliers does it depend on?"

## What the server gives the agent

Ten tools, all read-only: `guide_stock_research_manual`, `stock_engine_info_coverage_and_filter_names`, `stock_lookup_by_ticker_isin_or_name`, `search_stocks_by_theme`, `sum_and_screen_stock_revenue_breakdown_percentages`, `fetch_stock_profiles`, `fetch_stock_annual_report_notes`, `search_stock_annual_report_notes`, `similar_stocks_and_peers`, `present_stock_research_page`.

## What you should know

- ACE is a hosted service. Your questions to it (search themes, company names, filters) go to `api.acemarketmap.com`.
- Sign-in is with Google; ACE receives your basic profile from it (name, email address, picture). Nothing else from your Google account.
- Every tool only reads. Nothing is written, bought, sent or deleted, and nothing costs money. ACE is free to use today.
- ACE returns information taken from public annual reports. It is not investment advice.

## Links

- Website: https://www.acemarketmap.com
- All the ways to connect: https://www.acemarketmap.com/connect/
- Privacy policy: https://www.acemarketmap.com/privacy/ · Terms of use: https://www.acemarketmap.com/terms/
- Support: info@acemarketmap.com

Publisher: ACE Analytics Ltd.
