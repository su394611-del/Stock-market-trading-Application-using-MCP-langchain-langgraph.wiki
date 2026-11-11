# Guided Jupyter Notebook

The uploaded notebook contains **34 cells (22 code cells)** and covers local LangChain tools, manual execution, multiple LangGraph graph variants, MCP client discovery, and ReAct graph orchestration.

## Setup

```python
%pip install -r requirements.txt
```

Restart the kernel if prompted. Keep the notebook in the same directory as the Python files and run cells in order, or call `run_topic` independently.

```python
from MCP_Langchain_Langraph_Tools import run_topic
await run_topic('tools')
await run_topic('graph-prebuilt', graph_mermaid=True)
await run_topic('mcp-graph')
```

The MCP graph examples require third-party packages. The optional HTTP news server must be running separately when `include_news=True`. Live model requests require your own API key and may have costs.

The notebook is a learning workbook; some of its Markdown explanations are stored as code cells. That does not change the behavior of the standalone Python program.

---

[← Wiki Home](Home) · [Source repository](../)
