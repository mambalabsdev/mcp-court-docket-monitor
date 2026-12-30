# Court Docket Monitor MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-court-docket-monitor/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-court-docket-monitor) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-court-docket-monitor%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-court-docket-monitor&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-court-docket-monitor)](https://www.npmjs.com/package/@mambalabsdev/mcp-court-docket-monitor) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-court-docket-monitor)](https://www.npmjs.com/package/@mambalabsdev/mcp-court-docket-monitor) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-court-docket-monitor)](https://github.com/mambalabsdev/mcp-court-docket-monitor/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-court-docket-monitor) <a href="https://serverdex.io/server/com-mambabuilt-mcp-court-docket-monitor?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Court Docket Monitor: listed on Serverdex" width="123" height="40" loading="lazy"></a>
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mambalabsdev-mcp-court-docket-monitor-9962b239/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mambalabsdev-mcp-court-docket-monitor-9962b239)


An MCP server for the Mamba Labs Court Docket Monitor actor on Apify. Federal lawsuits where a company is a party, on your own CourtListener token.

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Give company or person names, or docket numbers, and your own free CourtListener API token. The actor searches the CourtListener RECAP Archive of US federal dockets with the official API and returns one row per docket: case name, docket number, court, date filed, open or terminated, nature of suit, cause, judge, parties, attorneys, and firms. Each party search row also carries `matched_party_role`: `plaintiff_side` or `defendant_side`, read from the case name. Filter by court and filing date. Requests go 12.5 s apart to stay inside CourtListener's default token limits.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-court-docket-monitor": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-court-docket-monitor"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `search_court_dockets` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "Find federal lawsuits filed against Tesla in the last 90 days."
- "List dockets in the Southern District of New York where Goldman Sachs is a party since 2025."
- "Look up docket 1:24-cv-01234 in nysd."

## Tool

`search_court_dockets`. One tool. Example arguments:

```json
{
  "parties": [
    "Tesla, Inc."
  ],
  "filed_in_last_days": 90
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `api_token` | string | no | Your own CourtListener API token, 40 letters and digits, from courtlistener.com/profile/api/ (a free account). It is stored encrypted by Apify, sent only to courtlistener.com, and never written to a row or a log. With no token the run writes one free row and reads nothing. |
| `parties` | array | no | Company or person names to find as a party on federal dockets, for example Tesla, Inc. One name per line. Repeats are searched once. In Clay, put the column inside a one item list. |
| `docket_numbers` | array | no | Docket numbers to look up, for example 1:24-cv-01234. Add a court in courts to narrow a number that more than one court uses. |
| `courts` | array | no | CourtListener court IDs to search, for example nysd, cand, ded, or ca9. Leave empty for every federal court. The list is at courtlistener.com/help/api/jurisdictions/. |
| `filed_in_last_days` | number | no | Only dockets filed in the last N days, for example 30. Empty or 0 for any date. When filed_after is also set, the later date wins. |
| `filed_after` | string | no | Only dockets filed on or after this date, YYYY-MM-DD. |
| `filed_before` | string | no | Only dockets filed on or before this date, YYYY-MM-DD. |
| `order` | string | no | newest (default) lists the latest filed dockets first, oldest the earliest, relevance by CourtListener's search score. |
| `exact_party` | boolean | no | yes (default) or no. With yes, a docket is returned and charged only when one of its parties holds every word of your name, in order; looser search hits are skipped free. With no, every docket CourtListener returns is kept. |
| `max_dockets_per_search` | number | no | Stop each name or number after this many docket rows. Default 50, at most 2000. |
| `max_requests` | number | no | Most CourtListener API calls this run makes. Default 40. A free CourtListener token allows 5 a minute, 50 an hour, and 125 a day; each call returns one page of dockets. Searches not reached get a free row. |
| `max_charge_usd` | string | no | Stop the run before its charges pass this amount in USD. Empty for no cap beyond the one set in Apify. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `docket-row`, one federal docket | $0.003 | $0.00285 | $0.0027 | $0.00255 |
| `apify-actor-start`, per run start | $0.006 | $0.006 | $0.006 | $0.006 |

A missing or refused token, a rate limit, searches with no match, API errors, and refused input are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/court-docket-monitor](https://apify.com/mambalabs/court-docket-monitor)

## License

MIT. See [LICENSE](LICENSE).
