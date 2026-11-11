# Tests and Validation

## Tests included in the uploaded source

- `python MCP_Langchain_Langraph_Tools.py --self-test`: checks sample prices, simulated trades, regex parsing, source-file presence.
- `python -m unittest discover -v`: nine unit tests in `test.py` for deterministic tools, validation and prefix handling.

```powershell
python MCP_Langchain_Langraph_Tools.py --self-test
python -m unittest discover -v
python -m py_compile MCP_Langchain_Langraph_Tools.py stock_market_mcp_server.py news_mcp_server.py test.py
```

## Validation scope of the documentation package

The package build ran the built-in standard-library self-test and the nine `unittest` cases and checked archive integrity and original-file hashes. It did **not** validate actual OpenAI/Tavily requests, installed LangChain/MCP SDK compatibility, MCP handshakes, or real network connectivity.

## Suggested integration tests

1. Install source `requirements.txt` in a fresh Python 3.12 environment.
2. Run `--topic tools` and `--topic graph-prebuilt`.
3. Run `--topic mcp-client`, confirm STDIO tool discovery.
4. Launch `news_mcp_server.py`, rerun the client with `--include-news`.
5. Only after granting API access, verify `--live` calls and logs.

Do not call any fixed example price “live market data” in test reports.

---

[← Wiki Home](Home) · [Source repository](../)
