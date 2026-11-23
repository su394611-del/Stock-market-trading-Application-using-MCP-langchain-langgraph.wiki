# Project Structure and Source Map

The repository contains:

```text
MCP_Langchain_Langraph_Tools.py       # CLI, tools, model selection, LangGraph and MCP client
MCP_Langchain_Langraph_Tools.ipynb    # 34-cell guided workbook
stock_market_mcp_server.py            # STDIO stock MCP server
news_mcp_server.py                    # Local HTTP news MCP server
requirements.txt                      # Declared dependencies
run_windows.cmd                       # Windows launcher
test.py                               # Unit tests and graph error regression checks
.env.example                          # Placeholder API-key names, no secrets
.gitignore                            # Keeps .env, virtual environments and caches out of Git
README.md, License.txt                # Documentation and Apache 2.0 license
index.html, assets/                   # Project website (GitHub Pages)
lab/agent-lab.html                    # Interactive Agent Lab page
lab/run_agent_lab.py                  # Regenerates lab/agent-lab-data.json
robots.txt, sitemap.xml               # Crawler files for the project site
```

The Wiki pages live in the separate Wiki repository (`https://github.com/su394611-del/Stock-market-trading-Application-using-MCP-langchain-langgraph.wiki.git`).

## Main implementation boundaries

- `fake_price`, `simulated_trade` and `interpret_demo_request`: pure-Python demonstration and validation.
- `make_tools`: LangChain wrappers around the demo functions.
- `DemoToolCallingModel`: deterministic `bind_tools` / `invoke` / `ainvoke` offline adapter.
- `choose_llm`: offline demo or optional OpenAI/Anthropic model selection.
- `build_graph`: graph variants and routing.
- `mcp_connections`, `_run_mcp_client`, `_run_mcp_graph`: MCP adapters and execution.
- `run_topic` and `main`: CLI orchestration and entry point.

---

[← Wiki Home](Home) · [Source repository](../)
