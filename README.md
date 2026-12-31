# Talcoe MCP servers

Remote MCP servers that give AI agents public web data: government bids, council agendas, business registries, YouTube, job postings, startups and electronic parts. There is nothing to install or run. [Talcoe Government Bids](servers/talcoe-government-bids) is free and needs no account. Every other server is a set of [Talcoe actors on Apify](https://apify.com/talcoe) loaded into Apify's hosted MCP server.

| Server | Ask it | Tools inside |
|---|---|---|
| [Talcoe Government Bids](servers/talcoe-government-bids) | "Find roofing bids in Texas due in the next two weeks." | Free, with no account: open bids by trade and state, and SAM.gov notices by NAICS code and set-aside |
| [US Government Bids](servers/us-government-bids) | "Find janitorial bids in Arizona due this month." | Open bids and RFPs, federal contract awards, SBIR and STTR awards |
| [Public Meeting Agendas](servers/public-meeting-agendas) | "What contracts are on Denver's committee agendas this week?" | City council, county board and school board agenda items |
| [US Business Entities](servers/us-business-entities) | "List plumbing LLCs formed in Colorado this month." | Business registry records from CO, NY, OR and CT |
| [YouTube Data](servers/youtube-data) | "Pull the transcript of this video and summarize it." | Search, video details, transcripts with timestamps, comments, every video on a channel |
| [Job Postings](servers/job-postings) | "Find remote platform engineer roles paying at least $160k." | Open roles from Greenhouse, Lever, Ashby, Workday, SmartRecruiters, USAJOBS and remote boards |
| [Y Combinator Companies](servers/yc-companies) | "Which Winter 2025 companies in industrials are hiring?" | The YC company directory by batch, industry, status and hiring |
| [LCSC Electronic Components](servers/lcsc-electronic-components) | "Find in stock ESP32-S3 modules at LCSC and compare the price at 100 units." | Parts by keyword, part number, category or maker, with live stock, price breaks, specs and datasheets |

## Connect

Talcoe Government Bids needs no token. Add its URL and ask.

```bash
claude mcp add --transport http talcoe-government-bids "https://talcoe.com/api/mcp?src=mcp"
```

Every other server is one URL, listed on its page. Send your Apify API token in the `Authorization` header. You can create a token at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations).

To add the bids server to Claude Code, run this command with your token in place of YOUR_APIFY_TOKEN.

```bash
claude mcp add --transport http us-government-bids "https://mcp.apify.com/?tools=talcoe/us-government-bids-rfps,talcoe/usaspending-awards,talcoe/sbir-awards" --header "Authorization: Bearer YOUR_APIFY_TOKEN"
```

Cursor reads `~/.cursor/mcp.json`, and other clients that take a URL plus headers use the same shape.

```json
{
  "mcpServers": {
    "us-government-bids": {
      "url": "https://mcp.apify.com/?tools=talcoe/us-government-bids-rfps,talcoe/usaspending-awards,talcoe/sbir-awards",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```

VS Code reads `.vscode/mcp.json` and can prompt for the token.

```json
{
  "inputs": [
    { "id": "apify_token", "type": "promptString", "description": "Apify API token", "password": true }
  ],
  "servers": {
    "us-government-bids": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=talcoe/us-government-bids-rfps,talcoe/usaspending-awards,talcoe/sbir-awards",
      "headers": { "Authorization": "Bearer ${input:apify_token}" }
    }
  }
}
```

Clients that support MCP sign in (OAuth) can connect with the URL alone and log in to Apify in the browser.

## Pricing

Talcoe Government Bids costs nothing. On the other servers, results cost 0.3 to 1.5 cents each, billed to your Apify account at the actor's Store price, and each run carries a small start charge. The server pages list every price. An agent without an Apify account can buy a prepaid token with USDC over x402, with Skyfire or with a US card at [agi.apify.com](https://agi.apify.com).

## The bids by email

Contractors who want the new bids in their inbox each morning can use [Talcoe Bid Alerts](https://talcoe.com/bids). You pick your trades and states, and the first 14 days are free with no card. The site lists open bids by trade and by state, for example [janitorial bids](https://talcoe.com/bids/janitorial) and [bids in Texas](https://talcoe.com/bids/texas).

An AI agent can start that trial for the person it works for. The steps are in [talcoe.com/llms.txt](https://talcoe.com/llms.txt).

## Registry

The `server.json` files in `servers/` are the listings published to the [official MCP Registry](https://registry.modelcontextprotocol.io) under `io.github.musama000/*`.

Open an issue if a tool breaks or you need a source we don't cover yet.
