# Tool Catalog and Example Behavior

## Local LangChain tools and STDIO MCP tools

| Tool | Arguments | Example result | Real execution? |
|---|---|---|---|
| `stock_price` | `name: str` | `175.0` for Apple | No, fixed illustrative USD number |
| `buy_stock` | `name: str`, `qty: int` | `SIMULATION ONLY... No trade was placed.` | No |
| `sell_stock` | `name: str`, `qty: int` | `SIMULATION ONLY... No trade was placed.` | No |

Known symbols in the code include Apple, Microsoft, Google/Alphabet, IBM, Tesla and Nvidia; unknown names yield a placeholder `100.0`, **not** an exchange quote.

## Optional HTTP MCP news tools

| Tool | Arguments | Output |
|---|---|---|
| `market_news` | `query: str` | Synthetic example headline text; no articles fetched |
| `market_sentiment` | `symbol: str` | Synthetic placeholder; no actual sentiment computation |

The adapter may prefix discovered names (`stock_stock_price`, `news_market_news`). The regex-based offline parser resolves these prefixes when possible.

## Guardrails already implemented

- Simulated trade `action` must be `buy` or `sell`.
- Company name must be nonempty.
- Quantity must be a strictly positive integer. Local LangChain tools and the MCP stock server reject booleans and non-integer values.
- No money, credentials, portfolio or orders are transferred.

Read [Security and Safety](Security-and-Safety) before extending with real financial integrations.

---

[← Wiki Home](Home) · [Source repository](../)
