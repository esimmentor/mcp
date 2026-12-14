# eSIM Mentor MCP server

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/esimmentor/mcp) [![Claude connector](https://img.shields.io/badge/Claude-connector-087F58)](https://claude.ai/directory/connectors/esim-mentor) [![ChatGPT plugin](https://img.shields.io/badge/ChatGPT-plugin-12233F)](https://chatgpt.com/plugins/plugin_asdk_app_6b1abdefc7f08191840d855b5a3b95a1) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.esimmentor%2Fesim--comparator-12233F)](https://registry.modelcontextprotocol.io/v0/servers?search=com.esimmentor)

Homepage: https://esimmentor.com/ai/

Compare travel eSIM plans from reviewed providers inside any AI assistant. Ask for a destination, trip length and data amount and get plans ordered by price only, each with the date the price was checked on the provider's own site.

- **Server URL:** `https://esimmentor.com/mcp`
- **Transport:** Streamable HTTP (remote, stateless)
- **Auth:** none. Read-only, no account, no personal data.
- **Registry name:** `com.esimmentor/esim-comparator` (Official MCP Registry)

![Plan cards](screenshots/card-jp.png)

## Tools

| Tool | What it does |
|---|---|
| `search_esim_plans` | Plans for one destination, days and data, cheapest first |
| `plan_multi_country_trip` | One eSIM for the whole trip versus one local eSIM per country |
| `compare_providers` | Side-by-side facts for reviewed providers |
| `estimate_trip_data` | How much data a trip needs |
| `get_destination_guide` | Networks, coverage and tips for a destination |
| `get_price_index` | Typical eSIM prices per country (World eSIM Price Index) |
| `check_phone_esim` | Does a phone model support eSIM |
| `find_destination` | Resolve a country, region or city name |
| `get_coupon` | eSIM Mentor's own verified code for a provider, if any |

Results come with interactive plan cards in hosts that support MCP Apps (Claude, ChatGPT and others), and with plain text everywhere else.

## Add it to your assistant

**Claude (web, desktop, mobile):** Settings, Connectors, Add custom connector, paste `https://esimmentor.com/mcp`.

**ChatGPT:** open [eSIM Mentor in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b1abdefc7f08191840d855b5a3b95a1) and click **Install plugin**.

**Claude Code:**
```
claude mcp add --transport http esim-mentor https://esimmentor.com/mcp
```

**Cursor / VS Code / Windsurf / Cline** (`mcp.json`):
```json
{ "mcpServers": { "esim-mentor": { "url": "https://esimmentor.com/mcp" } } }
```

**Gemini CLI:**
```
gemini extensions install https://github.com/esimmentor/mcp
```

Step-by-step guide for every app (ChatGPT, Claude, Perplexity, Le Chat, Manus, Cursor, VS Code): https://esimmentor.com/find-cheapest-esim-chatgpt-claude/

## Example prompts

- Cheapest eSIM for 10 days in Japan with 10 GB
- One eSIM for France, Italy and Spain for two weeks
- How much data do I need for 7 days in Bali?
- Does the iPhone 15 from China support eSIM?

## How results are chosen

Only providers eSIM Mentor has reviewed are listed. Results are ordered by price only; no provider pays for position. Prices come from each provider's own site and show the date they were checked. Method: https://esimmentor.com/how-we-test/

Buy links are affiliate links: eSIM Mentor may earn a commission at no extra cost to the buyer.

## Support

- Contact: https://esimmentor.com/contact-us/
- Privacy policy: https://esimmentor.com/privacy-policy/
- Changes: see [CHANGELOG.md](CHANGELOG.md)
