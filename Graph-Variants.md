# LangGraph Variants and Control Flow

The project implements **five** `build_graph` variants, progressively adding tool execution.

| `variant` | Routing | Tool executor | Outcome |
|---|---|---|---|
| `basic` | `START → agent → END` | None | Model may propose tool calls, not execute them |
| `manual-tools` | Always `agent → tools → END` | Custom `execute_tools` | Manual tool execution; no conditional shortcut |
| `conditional` | `tools_condition` | Custom `execute_tools` | End if no tool calls |
| `prebuilt` | `tools_condition` | LangGraph `ToolNode` | Run tools, then end |
| `react` | `tools_condition` | LangGraph `ToolNode` | Loop `tools → agent` until no calls |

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

### Commands

```powershell
python MCP_Langchain_Langraph_Tools.py --topic graph-basic --graph-mermaid
python MCP_Langchain_Langraph_Tools.py --topic graph-manual-tools
python MCP_Langchain_Langraph_Tools.py --topic graph-conditional
python MCP_Langchain_Langraph_Tools.py --topic graph-prebuilt
python MCP_Langchain_Langraph_Tools.py --topic react --graph-mermaid
```

`--graph-mermaid` prints the Mermaid graph generated from the compiled LangGraph object; the diagrams in this Wiki are curated architecture views and not a substitute for runtime output.

---

[← Wiki Home](Home) · [Source repository](../)
