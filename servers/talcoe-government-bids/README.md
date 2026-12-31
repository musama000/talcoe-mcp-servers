# Talcoe Government Bids MCP server

Ask: "Find roofing bids in Texas due in the next two weeks."

This server is free. It needs no account and no token.

## URL

```
https://talcoe.com/api/mcp?src=mcp
```

Add it to Claude Code with one command.

```bash
claude mcp add --transport http talcoe-government-bids "https://talcoe.com/api/mcp?src=mcp"
```

Cursor and other clients that take a URL use the same address with no headers. Its page for Claude users is [talcoe.com/apps/claude](https://talcoe.com/apps/claude).

## Tools

| Tool | Returns |
|---|---|
| `search_open_bids` | Open bids and RFPs from federal, state and local buyers, filtered by trade, state, keywords, posted date and due date. Each bid carries its buyer, due date, source portal and a link to the official posting. |
| `search_federal_notices` | Open SAM.gov contract notices, filtered by NAICS code, product service code, set-aside, notice type, place of performance, agency, keywords and dates. Each notice links to its page on SAM.gov. |
| `list_bid_filters` | The trades, states, portals, notice types and set-asides that the two search tools accept, with live counts and the date of the latest refresh |

All three tools only read. The bid list is refreshed each morning and holds only bids whose due date has not passed. A search returns up to 50 results, newest first.

## Prompts to try

- "Find roofing bids in Texas due in the next two weeks."
- "Which janitorial bids were posted in Ohio since Monday?"
- "Show open SAM.gov notices under NAICS 561720 that are set aside for small business."
- "Which trades can I search, and how many bids are open in each?"

## More data, billed per result

[US Government Bids](../us-government-bids) runs on Apify and adds federal contract awards and SBIR awards. It needs an Apify token and bills per result.

## The same bids by email

[Talcoe Bid Alerts](https://talcoe.com/bids) emails a contractor the new bids that match their trades and states each morning. The first 14 days are free and need no card. An AI agent can start the trial for the person it works for, and [talcoe.com/llms.txt](https://talcoe.com/llms.txt) has the steps.
