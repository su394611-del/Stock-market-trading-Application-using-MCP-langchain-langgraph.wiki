# Low-Level Design (LLD): Functions, Classes and Data Flow

## Class and module relationships

In the diagram, only `DemoToolCallingModel` is a class defined by the project. The other project *module* boxes group functions from their actual Python files; `MCPAdapter`, `StateGraph` and `ToolNode` are third-party framework types.

```mermaid
classDiagram
    direction TB
    class DemoToolCallingModel {
      +tools : Sequence
      +bind_tools(tools) DemoToolCallingModel
      +invoke(messages) AIMessage
      +ainvoke(messages) AIMessage
    }
    class AppFunctions {
      <<module>>
      +fake_price(name) float
      +simulated_trade(action, name, qty) str
      +interpret_demo_request(text, allowed_tools) list
      +make_tools() list
      +choose_llm(live, model_name) object
      +build_graph(llm, tools, variant) CompiledGraph
      +mcp_connections(include_news) dict
      +run_topic(topic, live, include_news) coroutine
      +main(argv) int
    }
    class MCPStockServer {
      <<module>>
      +stock_price(name) float
      +buy_stock(name, qty) str
      +sell_stock(name, qty) str
    }
    class MCPNewsServer {
      <<module>>
      +market_news(query) str
      +market_sentiment(symbol) str
    }
    class MCPAdapter {
      <<external>>
      +list_tools() list
    }
    class StateGraph {
      <<external>>
      +add_node(name, fn)
      +add_edge(start, end)
      +add_conditional_edges(start, router)
      +compile() CompiledGraph
    }
    class ToolNode {
      <<external>>
    }
    AppFunctions ..> DemoToolCallingModel : constructs offline
    AppFunctions ..> MCPAdapter : discovers server tools
    AppFunctions ..> StateGraph : builds
    StateGraph ..> ToolNode : hosts prebuilt tools
    MCPAdapter ..> MCPStockServer : STDIO
    MCPAdapter ..> MCPNewsServer : localhost HTTP optional
    MCPStockServer ..> AppFunctions : reuses safe functions
```

## Core design contracts

| Function / type | Inputs | Output | Behavior |
|---|---|---|---|
| `fake_price` | company name | `float` | Fixed illustrative USD value; unknown company → `100.0` |
| `simulated_trade` | action, name, positive integer qty | `str` | Validates action/qty; returns **no-order-placed** text |
| `interpret_demo_request` | text, tool names | list of call dictionaries | Simple regex; prefixed MCP tool names supported |
| `DemoToolCallingModel.invoke` | messages | `AIMessage` | Tool-call selection or demo response |
| `make_tools` | none | three LangChain tools | Wraps stock price/buy/sell examples |
| `choose_llm` | `live`, `model_name` | demo, ChatOpenAI or ChatAnthropic | Requires API key when live |
| `build_graph` | model, tools, variant | compiled graph | Adds agent, manual/prebuilt tool nodes and edges |
| `mcp_connections` | include-news flag | MCP config dictionary | Local STDIO, optional localhost HTTP server |
| `_run_mcp_graph` | model, include-news, react | graph result | MCP tool discovery + async graph invocation |

## MessagesState and routing

`MessagesState` holds accumulated `HumanMessage`, `AIMessage` and `ToolMessage` objects; `call_model` appends the model response. `tools_condition` branches based on whether the last model message contains tool calls. `ToolNode` executes the selected tool requests.

```mermaid
flowchart TD
    S([START]) --> Agent["agent: bound.invoke(messages)"]
    Agent --> Mode{"Graph variant"}
    Mode -->|basic| E([END])
    Mode -->|manual-tools| Manual["execute_tools - unconditional"]
    Manual --> E
    Mode -->|conditional| Decide1{"tools_condition"}
    Decide1 -->|No calls| E
    Decide1 -->|Calls| Manual2["execute_tools - manual dispatch"]
    Manual2 --> E
    Mode -->|prebuilt| Decide2{"tools_condition"}
    Decide2 -->|No calls| E
    Decide2 -->|Calls| Node["ToolNode(tools)"]
    Node --> E
    Mode -->|react| Decide3{"tools_condition"}
    Decide3 -->|No calls| E
    Decide3 -->|Calls| ReactTools["ToolNode(tools)"]
    ReactTools --> Agent
```

## Error paths and boundaries

- Unsupported graph variants raise `ValueError`.
- `simulated_trade` rejects empty names, unsupported actions and non-positive/non-integer quantities.
- Live mode without `OPENAI_API_KEY` raises `RuntimeError`.
- MCP news operations require a separately started local server.
- No persistence, transaction handling, broker API or market feed exists.

---

[← Wiki Home](Home) · [Source repository](../)
