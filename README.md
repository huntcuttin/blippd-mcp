# Blippd MCP server

Game release times and prices on the US Nintendo eShop, Xbox, PlayStation Store and Steam, for Claude, ChatGPT and any MCP client.

**Endpoint:** `https://www.blippd.app/api/mcp` (Streamable HTTP, no account, no key, read-only)

It's a hosted server run by [Blippd](https://www.blippd.app), a free iPhone app for game launch and sale alerts. This repo holds the listing and docs; the server itself runs on blippd.app.

## Ask it things like

- When does Monster Hunter Wilds come out on Switch 2?
- Is Cyberpunk 2077 on sale, and where is it cheapest?
- Which of Metroid Prime 4, Elden Ring and Celeste are on sale right now?
- What Switch 2 games come out in January?
- What Pokemon games are coming out?
- What eShop sales end this week?

Release answers give the day and, when known, the exact minute in Pacific and Eastern time, and say whether the store or publisher confirmed it or Blippd expects it. Price answers give the current price on each store, the discount, the lowest price Blippd has seen, and which store is cheapest. Every answer links to the game's page on blippd.app.

## Tools

| Tool | What it answers |
|---|---|
| `get_release_time` | When a game comes out on each store, with the time in PT and ET when known |
| `get_game_price` | Current price, discount and lowest price seen on each store |
| `get_best_price` | Whether a game is on sale and which store is cheapest right now |
| `search_games` | Find a game by name, typos included |
| `list_upcoming_games` | Upcoming games by store, month or franchise, up to a year ahead |
| `list_launches_this_week` | Games releasing in the next 7 days |
| `list_sales_ending_soon` | Sales that end in the next few days |

All tools are read-only.

## Connect

**Claude:** add Blippd from the [Claude connector directory](https://claude.ai/directory/connectors/blippd), or add a custom connector with the URL `https://www.blippd.app/api/mcp`.

**Claude Code:**

```bash
claude mcp add --transport http blippd https://www.blippd.app/api/mcp
```

**Any MCP client:** point it at `https://www.blippd.app/api/mcp` over Streamable HTTP. No auth.

## Limits and privacy

Rate limited per IP address. The server stores none of the questions it gets; see [blippd.app/privacy](https://www.blippd.app/privacy). Docs: [blippd.app/developers](https://www.blippd.app/developers#mcp). Support: alerts@blippd.app.

Blippd is not affiliated with or endorsed by Nintendo, Microsoft, Sony Interactive Entertainment or Valve.
