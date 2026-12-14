# Outfame developer documentation

Outfame is an Instagram growth service, with TikTok support, that grows your account by engaging the followers of accounts and hashtags you choose, so they discover you and choose to follow. You add your account by its username only; Outfame never asks for your Instagram password. Plans start at $49 for the first month, and you can cancel anytime.

Outfame also has a public, read-only interface for AI agents and developers. It answers four questions without an account or an API key: what the plans are and what the first month costs, which free tools exist, which blog articles cover a topic, and how a person signs up. Prices are always first-month prices in US dollars.

| Interface | Address | What it does |
| --- | --- | --- |
| [REST API](rest-api.md) | `https://www.outfame.com/api/agents/v1` | JSON for plans, free tools, blog search and a health check. |
| [MCP server](mcp-server.md) | `https://www.outfame.com/mcp` | Five read-only tools over Streamable HTTP, stateless, no authentication. |
| [A2A agent](a2a-agent.md) | `https://www.outfame.com/a2a` | Ask in plain language; the reply is one message with a text part and a data part. |
| OpenAPI 3.1 | `https://www.outfame.com/openapi.json` | The machine-readable description of the REST API. |

A person starts with Outfame at <a href="https://www.outfame.com/setup">www.outfame.com/setup</a>. The source repository for the `outfame-mcp` package is <a href="https://github.com/outfame-team/outfame-mcp">github.com/outfame-team/outfame-mcp</a> (MIT).

---

Canonical source: <a href="https://www.outfame.com/docs/agents">https://www.outfame.com/docs/agents</a>
