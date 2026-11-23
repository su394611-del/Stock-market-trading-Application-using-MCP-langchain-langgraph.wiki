# MCP Integration and Transport Design

## Server topology

```mermaid
flowchart TB
    subgraph Host["Local developer machine"]
      CLI["Python CLI / Jupyter"] --> Adapter["MCPAdapter"]
      Adapter -->|"spawn / STDIO"| Stock["stock_market_mcp_server.py"]
      Adapter -->|"Streamable HTTP 127.0.0.1:8000/mcp"| News["news_mcp_server.py (optional)"]
      Stock --> Data["DEMO_USD_PRICES + simulated_trade"]
      News --> Synthetic["Synthetic news + sentiment"]
    end
    CLI -.->|"--live and provider API key"| External["OpenAI or Anthropic API"]
    CLI -.->|"Tavily binding only, no execution here"| Search["TavilySearch"]
```

### STDIO stock server

`mcp_connections()` configures an MCP server called `stock`, using `sys.executable` and an absolute path to `stock_market_mcp_server.py`. The MCP adapter spawns the process and exchanges protocol messages over STDIO. The server reuses the safe stock functions in the main Python module.

### Optional HTTP news server

`news_mcp_server.py` exposes `market_news` and `market_sentiment` over the **local** endpoint `http://127.0.0.1:8000/mcp`. Start it separately when passing `--include-news`. The CLI exits if either requested news tool is unavailable. Both servers return validation errors with the reason in the tool response.

```powershell
# First terminal
python news_mcp_server.py

# Second terminal
python MCP_Langchain_Langraph_Tools.py --topic mcp-client --include-news
```

### Client flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant CLI as run_topic(mcp-graph)
    participant Adapter as MCPAdapter
    participant Stock as Stock MCP server (STDIO)
    participant Graph as LangGraph ReAct / ToolNode
    participant Model as Demo / ChatOpenAI / ChatAnthropic
    User->>CLI: --topic mcp-graph
    CLI->>Adapter: Open configured MCP servers
    Adapter->>Stock: Spawn python stock_market_mcp_server.py
    Stock-->>Adapter: Tool schemas (price/buy/sell)
    Adapter-->>CLI: list_tools()
    CLI->>Graph: build_graph(model, MCP tools)
    Graph->>Model: invoke(messages)
    Model-->>Graph: tool_calls (stock_stock_price)
    Graph->>Adapter: MCP tool async invocation
    Adapter->>Stock: stock_price("Apple")
    Stock-->>Adapter: fixed example price
    Adapter-->>Graph: tool response
    Graph-->>CLI: final MessagesState
    CLI-->>User: printed simulated output
    Note over Adapter,Stock: An optional news server connects separately over local HTTP
```

### Compatibility caveat

The uploaded project specifies `langchain[mcp]>=1.4,<2.0` and `mcp[cli]>=2.0,<3.0`, using `langchain.mcp.MCPAdapter` and `mcp.server.MCPServer` patterns. This Wiki **documents the uploaded API choices**; their compatibility with whatever packages are installed in your environment requires an integration test. Do not assume these packages are installed or functional merely because the offline self-tests pass.

---

[← Wiki Home](Home) · [Source repository](../)
