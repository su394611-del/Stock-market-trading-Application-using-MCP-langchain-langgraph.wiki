# Environment Configuration

## Environment variables

| Variable | Required? | Purpose |
|---|---|---|
| `OPENAI_API_KEY` | With `--live` for OpenAI models | ChatOpenAI API access |
| `ANTHROPIC_API_KEY` | Only with `--live` with a model name starting with `claude` | Claude models through LangChain Anthropic |
| `TAVILY_API_KEY` | Only with `--topic tavily --live` | Tavily search tool demo |

### Create local environment file

```powershell
Copy-Item .env.example .env
notepad .env
```

**Never commit `.env` or real API keys.** The repository includes `.gitignore` (which ignores `.env`) and an `.env.example` file with placeholders only. The script loads `.env` relative to the Python source location, rather than depending on the current directory.

## SDK dependencies from source

```text
langchain[mcp]>=1.4,<2.0
langgraph>=1.0,<2.0
langchain-openai>=1.0,<2.0
langchain-anthropic>=1.0,<2.0
langchain-tavily>=0.2,<1.0
mcp[cli]>=2.0,<3.0
python-dotenv>=1.0,<2.0
ipykernel>=6.29
nbformat>=5.10
```

These are the **declared source requirements**, not a claim that every combination has been integration-tested.

---

[← Wiki Home](Home) · [Source repository](../)
