# Troubleshooting

| Symptom | Cause / next step |
|---|---|
| `ModuleNotFoundError: langchain` | Install `requirements.txt` using the Python interpreter running the script. |
| Missing API key | Only use `--live` after setting `OPENAI_API_KEY` in `.env`. |
| HTTP connection refused | Start `news_mcp_server.py` in a separate terminal before `--include-news`. |
| Tool not found | Check MCP tool naming with `--topic mcp-client`; tools may be server-prefixed. |
| `--graph-mermaid` no image | Flag prints Mermaid **text**. Paste into a GitHub Wiki Mermaid code block for rendering. |
| Jupyter event-loop error | Call `await run_topic(...)`, not `asyncio.run(...)`, in notebook cells. |
| PowerShell treats GitHub URL as a command | Use `Start-Process "https://github.com/OWNER/REPO"` or `git clone https://...`. |
| HTTP SDK import/transport mismatch | Check installed `mcp` and `langchain` versions against source `requirements.txt`; full dependency integration was not verified in the build environment. |
| Windows launcher does not start | Run `python MCP_Langchain_Langraph_Tools.py --topic all` explicitly instead. |
| Unexpected price | The app returns fixed examples, not exchange quotations. |

**Original README note:** Some README examples omit a space before `--topic`; use the correct commands in this Wiki. README references to `.env.example` are satisfied by the placeholder file added to this documentation package.

---

[← Wiki Home](Home) · [Source repository](../)
