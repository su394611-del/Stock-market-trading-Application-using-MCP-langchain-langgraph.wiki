# Getting Started

## Prerequisites

- Python 3.12 recommended by the source project.
- Git and a terminal (PowerShell examples below).
- Internet for installation; **not required** for the standard-library self-test.
- No GPU required.

## Set up on Windows

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

If the Python launcher is unavailable, use your installed Python 3.12 executable instead. From a Conda environment, `python -m pip install -r requirements.txt` also works.

Use `.\.venv\Scripts\python.exe` in place of `python` on Windows, or run `.\.venv\Scripts\Activate.ps1` first. Use the same environment in the terminal that starts the news server.

## Smoke test without installing dependencies

```powershell
python MCP_Langchain_Langraph_Tools.py --self-test
python -m unittest discover -v
```

## Explore lesson topics

```powershell
python MCP_Langchain_Langraph_Tools.py --list
python MCP_Langchain_Langraph_Tools.py --topic tools
python MCP_Langchain_Langraph_Tools.py --topic graph-prebuilt --graph-mermaid
python MCP_Langchain_Langraph_Tools.py --topic react
```

`--topic react` uses the STDIO MCP server and requires the listed dependencies. In this project, the demo model returns deterministic tool calls; to use an actual model, set up the environment keys and explicitly pass `--live`.

## Optional local news MCP server

In terminal 1:

```powershell
python news_mcp_server.py
```

In terminal 2:

```powershell
python MCP_Langchain_Langraph_Tools.py --topic mcp-client --include-news
```

This starts a **local** HTTP server; it does not retrieve real news. See [MCP Integration](MCP-Integration).

---

[← Wiki Home](Home) · [Source repository](../)
