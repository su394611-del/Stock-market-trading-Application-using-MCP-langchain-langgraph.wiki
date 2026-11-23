# Detailed Request and Tool Execution Sequences

## Offline Graph tool execution

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant CLI as Python CLI
    participant Graph as LangGraph
    participant Demo as DemoToolCallingModel
    participant Node as ToolNode
    participant Tool as buy_stock / sell_stock
    User->>CLI: --topic graph-prebuilt (offline)
    CLI->>Graph: invoke(MessagesState)
    Graph->>Demo: bound.invoke(messages)
    Demo-->>Graph: AIMessage(tool_calls)
    Graph->>Node: tools_condition -> tools
    Node->>Tool: invoke(name, qty)
    Tool-->>Node: SIMULATION ONLY message
    Node-->>Graph: ToolMessage
    Graph-->>CLI: completed messages
    CLI-->>User: printed tool calls and messages
    Note right of Tool: No broker API and no real orders
```

## MCP-backed graph execution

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

## Message flow

1. A human prompt is placed in `MessagesState`.
2. The bound offline demo model or live model returns an `AIMessage`.
3. `tools_condition` chooses tool execution if calls are present.
4. Tool execution produces `ToolMessage` objects. Expected validation failures carry `status="error"`. The demo model summarizes the latest batch and labels failures explicitly.
5. Prebuilt graphs end after the tools; the ReAct graph returns to the agent for another model step.
6. The CLI prints messages and tool-call metadata; no order is submitted to a broker.

The default ReAct graph uses `config={"recursion_limit": 8}` in the source. This limits model/tool loop traversal rather than authenticating or sandboxing external tools.

---

[← Wiki Home](Home) · [Source repository](../)
