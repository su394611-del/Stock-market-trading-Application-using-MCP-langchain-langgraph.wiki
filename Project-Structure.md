# Project Structure and Source Map

The archive supplies these **original** project files, preserved unchanged in the repository package:

```text
MCP_Langchain_Langraph_Tools.py       # CLI, tools, model selection, LangGraph and MCP client
MCP_Langchain_Langraph_Tools.ipynb    # 34-cell guided workbook
stock_market_mcp_server.py           # STDIO stock MCP server
news_mcp_server.py                   # Local HTTP news MCP server
requirements.txt                     # Declared dependencies
run_windows.cmd                      # Windows launcher from source archive
test.py                              # Unit tests
README.md                            # Source README (unaltered)
```

Added by this **documentation-only** package:

```text
wiki/                                # GitHub Wiki Markdown pages
  Home.md
  System-Architecture.md
  Low-Level-Design.md
  _Sidebar.md
  ...
docs/mermaid/                        # Standalone editable .mmd diagrams
scripts/publish-wiki.ps1             # Optional prompted Wiki publish helper
.env.example                         # Placeholder API-key names, no secrets
.gitignore                           # Ignore local keys, environments and caches
GITHUB_PUBLISHING.md                 # Step-by-step publishing guidance
```

## Main implementation boundaries

- `fake_price`, `simulated_trade` and `interpret_demo_request`: pure-Python demonstration and validation.
- `make_tools`: LangChain wrappers around the demo functions.
- `DemoToolCallingModel`: deterministic `bind_tools` / `invoke` / `ainvoke` offline adapter.
- `choose_llm`: offline versus optional ChatOpenAI selection.
- `build_graph`: graph variants and routing.
- `mcp_connections`, `_run_mcp_client`, `_run_mcp_graph`: MCP adapters and execution.
- `run_topic` and `main`: CLI orchestration and entry point.

---

[← Wiki Home](Home) · [Source repository](../)
