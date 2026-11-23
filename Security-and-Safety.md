# Security, Safety and Trust Boundaries

> **Not a brokerage application.** The repository has no real market feeds, exchange integrations, broker login, order execution, risk engine, position management or settlement.

```mermaid
flowchart LR
    Human["User prompt (untrusted)"] --> Validate["Offline rule parser or LLM tool selection"]
    Validate --> Dispatch["LangGraph tool selection"]
    Dispatch --> Quotes["fake_price(): fixed illustrative prices"]
    Dispatch --> Trade["simulated_trade(): qty / action validation"]
    Dispatch --> News["Synthetic market_news / market_sentiment"]
    Trade --> NoBroker["Text-only result: No trade was placed"]
    Quotes --> Output["Printed demo results"]
    News --> Output
    NoBroker --> Output
    Validate -.->|"only when --live"| API["OpenAI or Anthropic API"]
    Env["Local .env file (gitignored)"] -.-> API
    block1["NO broker credentials / NO trading orders"]
    block1 -.-> Trade
    style NoBroker fill:#eef7ee,stroke:#3b8b50
```

## Existing safeguards

- No broker API call is implemented; buy/sell functions explicitly return simulation-only text.
- Trade action and quantity are validated in `simulated_trade`.
- The optional news service binds to loopback (`127.0.0.1`) and returns synthetic content.
- Live model calls require an explicit `--live` flag and a local key.

## Security restrictions for publishing

- Keep `.env` and tokens out of Git; regenerate any credential ever committed accidentally.
- Do not expose the local demo news MCP server on a public interface: it has no authentication or deployment hardening.
- Treat prompts and future retrieved web content as untrusted inputs; avoid granting arbitrary command execution.
- Before integrating a real broker, add explicit human approval, account-level access restrictions, audit logs, idempotency, price/risk checks, secure credential management, rate limiting and reconciliation.

## Out-of-scope security capabilities

No implemented OAuth, persistent ledger, secrets manager, replay protection, regulatory compliance layer, or brokerage-order authorization exists. They should not be claimed in project marketing or architecture diagrams.

---

[← Wiki Home](Home) · [Source repository](../)
