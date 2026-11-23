# High-Level System Design (HLD)

## Scope

This architecture is a **teaching and orchestration application**, not a trading platform with market feeds, persistent portfolios, brokers, auth, databases, or order management. The entry points are a CLI and notebook; graph control flow is in LangGraph; optional tool access uses MCP.

```mermaid
flowchart LR
    User["Developer / Learner"] --> UI["Python CLI or Jupyter Notebook"]
    UI --> Router["run_topic(topic, options)"]
    Router --> Choice{"--live enabled?"}
    Choice -->|No| Demo["DemoToolCallingModel - deterministic rules"]
    Choice -->|Yes| LLM["ChatOpenAI or ChatAnthropic"]
    LLM -.-> Provider["OpenAI or Anthropic API - network and charges"]
    Router --> Local["make_tools - local stock tools"]
    Router --> Graph["LangGraph StateGraph and ToolNode"]
    Router --> Adapter["LangChain MCPAdapter"]
    Router --> Tavily["Optional TavilySearch binding - not auto-executed"]
    Choice --> Graph
    Local --> Graph
    Adapter --> Graph
    Adapter --> STDIO["STDIO MCP stock server"]
    Adapter --> HTTP["Local Streamable HTTP news server"]
    STDIO --> Fixed["Fixed sample USD prices / simulated trades"]
    HTTP --> News["Synthetic news / sentiment"]
    Graph --> Answer["Tool messages and terminal output"]
    Demo --> Graph
    style Fixed fill:#eef4ff,stroke:#4472c4
    style News fill:#eef4ff,stroke:#4472c4
```

## Runtime components

| Component | Responsibility | File / dependency |
|---|---|---|
| CLI / notebook | Invoke training topics and print messages | `MCP_Langchain_Langraph_Tools.py`, `.ipynb` |
| Demo model | Parse known prompts deterministically | `DemoToolCallingModel` |
| Live model (optional) | Generate actual model tool-call proposals | `ChatOpenAI` or `ChatAnthropic` |
| Local tools | Return fixed prices and simulated trades | `make_tools`, `fake_price`, `simulated_trade` |
| Graph | Route AI messages and tool messages | `build_graph`, `StateGraph`, `ToolNode` |
| MCP client | Discover server-side tools, invoke async | `langchain.mcp.MCPAdapter` |
| Stock MCP server | Expose fixed-price / simulation tools | `stock_market_mcp_server.py` |
| News MCP server (optional) | Return synthetic news/sentiment | `news_mcp_server.py` |
| Tavily demo | Bind search tool; no tool execution shown | `_run_tavily` |

## Key decisions

- Offline behavior defaults to a deterministic rule-based implementation, not a neural network.
- `--live` is opt-in and can incur API charges.
- STDIO stock MCP runs as a local child process; optional news server listens on `127.0.0.1:8000/mcp`.
- This project does not access a market data provider or brokerage.

See [MCP Integration](MCP-Integration), [Security](Security-and-Safety) and [Roadmap](Limitations-and-Roadmap).

---

[← Wiki Home](Home) · [Source repository](../)
