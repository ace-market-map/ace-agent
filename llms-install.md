# Installing ACE (for AI agents such as Cline)

ACE is a hosted, remote MCP server. There is nothing to clone, build or run locally, and no API key to ask the user for.

- Server URL: `https://api.acemarketmap.com/mcp`
- Transport: Streamable HTTP
- Sign-in: OAuth in the browser, with the user's Google account

## Cline (VS Code and other editors)

Add this entry to `cline_mcp_settings.json`, under `mcpServers`. Keep any servers that are already there.

```json
{
  "mcpServers": {
    "ace": {
      "type": "streamableHttp",
      "url": "https://api.acemarketmap.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Set `"type": "streamableHttp"` explicitly. Then ask the user to authorize ACE in the MCP Servers panel; a browser opens for the Google sign-in.

## Cline CLI

```bash
cline mcp add ace https://api.acemarketmap.com/mcp --transport http --yes
cline mcp
```

In the `cline mcp` wizard choose ACE, then "Authorize OAuth".

## Where a browser sign-in is not possible

The user makes a personal key once, on a machine with a browser:

```bash
npx acemap login
npx acemap keys create "my agent"
```

Then send it as a header. Never invent a key and never print the user's key back to them.

```json
{
  "mcpServers": {
    "ace": {
      "type": "streamableHttp",
      "url": "https://api.acemarketmap.com/mcp",
      "headers": { "Authorization": "Bearer ace_..." }
    }
  }
}
```

## Check that it works

Call the `stock_engine_info_coverage_and_filter_names` tool. It returns what ACE holds right now. Then read the manual with the `guide_stock_research_manual` tool before the first search.

All ten tools are read-only: `guide_stock_research_manual`, `stock_engine_info_coverage_and_filter_names`, `stock_lookup_by_ticker_isin_or_name`, `search_stocks_by_theme`, `sum_and_screen_stock_revenue_breakdown_percentages`, `fetch_stock_profiles`, `fetch_stock_annual_report_notes`, `search_stock_annual_report_notes`, `similar_stocks_and_peers`, `present_stock_research_page`.
