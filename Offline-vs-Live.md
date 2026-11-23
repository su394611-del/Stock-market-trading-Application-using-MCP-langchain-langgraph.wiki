# Offline Demonstration versus Live LLM Calls

| Feature | Default offline | `--live` |
|---|---|---|
| Model | `DemoToolCallingModel` rule-based logic | `ChatOpenAI` or `ChatAnthropic` |
| Model provider API key | Not needed | `OPENAI_API_KEY` by default or `ANTHROPIC_API_KEY` for a model name starting with `claude` |
| Network cost for model | None | Possible API charges |
| Price values | Fixed illustrative values | Still fixed illustrative values |
| Buy/sell | Simulated only | Still simulated only |
| News | Synthetic local tool | Still synthetic local tool |
| Real broker support | No | No |

## Live setup

1. Copy `.env.example` to `.env` inside your project directory.
2. Set the key for your selected provider locally. For Anthropic, pass `--model` with a Claude model ID starting with `claude`. Keep `.env` out of version control.
3. Invoke an opted-in live example:

```powershell
python MCP_Langchain_Langraph_Tools.py --topic tool-calling --live
```

For the Tavily demonstration, set `TAVILY_API_KEY` too. This demo **binds** a search tool and displays proposed tool calls; it does not automatically invoke those calls.

The configured model name is supplied by `MODEL_DEFAULT` in the source unless overridden by `--model`. Model access and pricing are external and may change.

---

[← Wiki Home](Home) · [Source repository](../)
