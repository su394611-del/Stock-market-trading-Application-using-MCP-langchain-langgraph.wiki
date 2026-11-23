# CLI and Notebook API Reference

## Common command-line options

| Option | Meaning |
|---|---|
| `--list` | Print all topic names |
| `--self-test` | Standard-library smoke test |
| `--topic TOPIC` | Select demonstration; default `all` |
| `--live` | Use a live model (OpenAI by default; Anthropic for `claude…` model names) instead of the deterministic demo |
| `--model NAME` | Model ID used with `--live`; names starting with `claude` use Anthropic and need `ANTHROPIC_API_KEY` |
| `--include-news` | Require the tools from the local HTTP news MCP server |
| `--graph-mermaid` | Print LangGraph-generated Mermaid source |

Topics: `tools`, `tool-calling`, `manual-execution`, `graph-basic`, `graph-manual-tools`, `graph-conditional`, `graph-prebuilt`, `tavily`, `mcp-client`, `mcp-graph`, `react`.

```powershell
python MCP_Langchain_Langraph_Tools.py --list
python MCP_Langchain_Langraph_Tools.py --self-test
python MCP_Langchain_Langraph_Tools.py --topic mcp-client
python MCP_Langchain_Langraph_Tools.py --topic react --include-news
```

### Jupyter

```python
from MCP_Langchain_Langraph_Tools import run_topic
await run_topic('tools')
await run_topic('graph-prebuilt', graph_mermaid=True)
```

Use `await` in notebook cells rather than nesting `asyncio.run` in the active Jupyter event loop.

---

[← Wiki Home](Home) · [Source repository](../)
