# Kukapay News MCP

Publicly hosted MCP server for aggregated crypto news and actionable market insights.

- **URL**: `https://news.kukapay.com/mcp`  
- **Transport**: `streamable_http`

### Features

- Instant access – just add the public URL and start using.
- Customizable news stream – filter by keywords, topics, or entities.
- Trending topics & entities – configurable time window.
- Daily sentiment index (-100 to +100) by keyword, topic, or entity.

### Tools (all streaming-ready)

| Tool name                | Parameters                                                                                   | Use case |
|--------------------------|----------------------------------------------------------------------------------------------|----------|
| `get_latest_news`        | `days`, `limit`, `keyword?`, `topic?`, `entity?`                                             | Get recent news with precise filters |
| `list_trending_topics`   | `days`, `limit`                                                                              | What the market is talking about |
| `list_trending_entities` | `days`, `limit`                                                                              | Who/which companies are dominating headlines |
| `get_sentiment_trend`    | `days`, `keyword?`, `topic?`, `entity?`                                                      | Daily sentiment curve under any filter |

### Quick Start (Claude Desktop / Cursor / Windsurf)

1. Open MCP settings → Add new tool
2. Fill in:
   ```
   Name:      Kukapay News
   URL:       https://news.kukapay.com/mcp
   Transport: streamable_http
   ```
3. Click “Refresh tools” — you’ll immediately see all tools with full descriptions and parameter hints.

### Example Prompts

```text
Show me the sentiment trend for the last 7 days about Tesla and Elon Musk
→ calls get_sentiment_trend { entity: "Elon Musk", keyword: "Tesla" }

List the top 10 trending topics today
→ calls list_trending_topics { days: 1, limit: 10 }

Get the 15 latest news containing “rate cut” in the past 3 days
→ calls get_latest_news { days: 3, keyword: "rate cut", limit: 15 }
```

### License

© 2025 [Kukapay](https://news.kukapay.com) – All rights reserved.
