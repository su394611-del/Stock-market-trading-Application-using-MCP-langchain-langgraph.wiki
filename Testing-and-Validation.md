# Tests and Validation

## Tests included in the uploaded source

- `python MCP_Langchain_Langraph_Tools.py --self-test`: checks sample prices, simulated trades, regex parsing, source-file presence.
- `python -m unittest discover -v`: checks in `test.py` for deterministic tools, input validation, MCP prefixes and graph error handling.

```powershell
python MCP_Langchain_Langraph_Tools.py --self-test
python -m unittest discover -v
python -m py_compile MCP_Langchain_Langraph_Tools.py stock_market_mcp_server.py news_mcp_server.py test.py
```

## Offline integration check

Install `requirements.txt` into the environment that runs the CLI. The built-in checks, 13 unit tests, and the offline run below passed with LangChain and MCP installed in the same virtual environment. The offline run exercised local STDIO tool discovery and calls. Live OpenAI, Anthropic, and Tavily requests require separate verification.

```powershell
python MCP_Langchain_Langraph_Tools.py --topic all --graph-mermaid
```

## Suggested integration tests

1. Install source `requirements.txt` in a fresh Python 3.12 environment.
2. Run `--topic tools` and `--topic graph-prebuilt`.
3. Run `--topic mcp-client`, confirm STDIO tool discovery.
4. Launch `news_mcp_server.py`, rerun the client with `--include-news`.
5. Only after granting API access, verify `--live` calls and logs.

Do not call any fixed example price “live market data” in test reports.

---

[← Wiki Home](Home) · [Source repository](../)
