---
name: ace
description: "ACE is the agentic stock market search engine: research any theme, find its niche players and walk the supply chain, all sourced directly from annual reports. Use when the user asks which companies are in a theme or field, who supplies or buys from a company, what share of revenue comes from an activity, where a company sells or operates, how a company earns, or which companies are similar to another."
---

# ACE: explore the stock market with your AI

ACE is the agentic stock market search engine: research any theme, find its niche players and walk the supply chain, all sourced directly from annual reports.

## What ACE holds

For each listed company it covers, ACE holds a card read from the company's annual report: what the company does,
how it earns and the share of revenue of each activity, who it sells to, where it sells and operates, and who it
deals with (customers, suppliers, partners, competitors). Behind each card are the notes of the reader that went
through the report, with the report's own figures and words.

ACE has no fixed list of industries. The user brings the definition and ACE returns the companies that match it.
ACE does not reason: it searches, ranks and returns. You do the thinking.

## Connect

ACE is a remote MCP server. It signs in with Google.

```
https://api.acemarketmap.com/mcp
```

This plugin adds that server for you. The first time ACE is used, Claude asks you to sign in with your Google
account. The sign-in opens a browser, so it needs a person: do not start it in an unattended session. ACE is also
listed as a connector in Claude's directory: https://claude.ai/directory/connectors/ace .

## Before the first search

Read ACE's manual with its `guide` tool. It explains the dimensions, how to build a search and how to read the
results. Then `engine_info` shows what ACE holds right now.

## The tools

| Tool | What it does |
|---|---|
| `guide` | ACE's manual, by topic. Read it first. |
| `engine_info` | What the engine holds, and the valid names for filters. |
| `lookup_companies` | Find a company by name, ticker or ISIN. |
| `cast` | Search all companies: one theme, its topics, and filters. |
| `revenue_total` | Add up the revenue shares of the driver rows you chose, and apply a bar. |
| `fetch_companies` | Read companies' cards. |
| `fetch_notes` | Read the notes behind a company's card. |
| `search_notes` | Search the notes, of one company or of all. |
| `similar_companies` | The companies most like a given one, from the angle you choose. |

All nine are read-only.

## Rules for every answer

- Take what companies do, earn and sell, and who they deal with, from ACE, not from memory.
- Name each company with its ticker, and show the evidence from its annual report.
- For a share of revenue, use `revenue_total`. Do not add up percentages yourself.
- If ACE holds nothing on something, say so.
- ACE gives information taken from public annual reports. It is not investment advice, and it may contain errors or
  be out of date.
- End with two or three next questions worth asking: research has no natural end.
