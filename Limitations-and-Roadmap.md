# Limitations and Responsible Roadmap

## Implemented features

- Local demo stock-price and trade tools (simulated).
- Deterministic offline tool-calling interface.
- Opt-in OpenAI or Anthropic tool-call proposals.
- Five LangGraph variants including a ReAct loop.
- Local STDIO MCP server and optional localhost news server.
- CLI, Jupyter examples and offline unit tests.

## Not implemented

- Live stock quotes, technical indicators or actual sentiment analysis.
- Broker account integration, portfolio execution or real order submission.
- Authentication, user identity, persistent storage, audit ledger, reconciliation and real-time risk controls.
- Production observability, deployment pipeline, container orchestration or multi-user web UI.

## Potential improvements (not present in current source)

1. Add mocked integration tests for MCP handshakes, async ToolNode execution and package-version compatibility.
2. Add typed tool schemas and consistent error/result objects.
3. Add structured logs, timing and tracing for LangGraph tool calls.
4. Add a genuine licensed market-data provider in **read-only** mode.
5. Add an authenticated, human-approved paper-trading sandbox before considering any real financial integration.
6. Separate model selection, tool service definitions, orchestration and CLI into modules once the demo grows.

These are suggestions, not claims about existing functionality.

---

[← Wiki Home](Home) · [Source repository](../)
