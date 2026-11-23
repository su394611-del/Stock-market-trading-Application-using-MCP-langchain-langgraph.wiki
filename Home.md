# Stock Market Tools · MCP · LangChain · LangGraph

**Engineering wiki for an offline-first stock-market tool-orchestration project.**

> **Simulation-only.** Prices are static examples, news is synthetic, and buy/sell actions return text without contacting a broker. This project does not execute trades or make investment recommendations.

### At a glance

| Layer | Implemented here |
|---|---|
| Entry points | Python CLI and guided Jupyter notebook |
| Orchestration | LangGraph `MessagesState`, graph variants, `ToolNode`, `tools_condition` |
| Tools | LangChain `@tool` functions for illustrative prices and trades |
| Model modes | Deterministic offline `DemoToolCallingModel`; optional OpenAI or Anthropic via `--live` |
| MCP | STDIO stock server; optional localhost Streamable HTTP news server |
| Optional search | Tavily tool-binding demonstration (not an executed search workflow) |
| Verification | Python self-test and `unittest` suite |

### Start here

1. [Installation and quick start](Getting-Started)
2. [High-level system design (HLD)](System-Architecture)
3. [Low-level system design (LLD)](Low-Level-Design)
4. [LangGraph execution variants](Graph-Variants)
5. [MCP servers and transports](MCP-Integration)
6. [Security and limitations](Security-and-Safety)

### High-level architecture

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

This diagram includes optional components as dashed paths where appropriate. Nothing in the project connects to a brokerage order-execution API.

---

[← Wiki Home](Home) · [Source repository](../)
