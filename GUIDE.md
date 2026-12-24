# LangChain Quick Guide

My personal notes. Short and simple. New things I learn go in **"My Log"** at the bottom.

---

## 1. What this project has

| Thing | What it is |
|---|---|
| `uv` | Tool that installs packages and runs Python |
| `.venv/` | Project's own Python box (made by uv) |
| `pyproject.toml` | List of packages I use |
| `uv.lock` | Exact versions (don't edit by hand) |
| `.env` | Secret API keys (never share, never commit) |
| `main.py` | My code starts here |

Packages installed: `langchain`, `langchain-openai`, `langchain-anthropic`, `langchain-google-genai`, `python-dotenv`, `black`, `isort`. Python 3.12.

Docs: [uv](https://docs.astral.sh/uv/) · [LangChain overview](https://docs.langchain.com/oss/python/langchain/overview)

---

## 2. Start a NEW project (copy-paste)

```bash
# 1. make folder + project
uv init my-new-project
cd my-new-project

# 2. add packages (pick the AI company you need)
uv add langchain python-dotenv
uv add langchain-google-genai     # Gemini
uv add langchain-anthropic        # Claude
uv add langchain-openai           # OpenAI

# 3. dev tools (optional)
uv add --dev black isort

# 4. make secret file
touch .env

# 5. run
uv run main.py
```

`uv init` already makes `.gitignore`, so `.env` should be listed there. Check it.

Docs: [uv projects](https://docs.astral.sh/uv/guides/projects/)

---

## 3. API keys (`.env` file)

Put one key per line. No quotes, no spaces:

```
GOOGLE_API_KEY=xxxx
ANTHROPIC_API_KEY=xxxx
OPENAI_API_KEY=xxxx
```

Get keys here:
- Gemini: https://aistudio.google.com/apikey
- Claude: https://console.anthropic.com/
- OpenAI: https://platform.openai.com/api-keys

> Key leaked? Delete it on the website and make a new one.

---

## 4. First code (`main.py`)

```python
from dotenv import load_dotenv
from langchain.chat_models import init_chat_model

load_dotenv()  # reads .env

# format: "provider:model-name"
model = init_chat_model("google_genai:gemini-2.5-flash")
# model = init_chat_model("anthropic:claude-sonnet-5-5")
# model = init_chat_model("openai:gpt-4o-mini")

reply = model.invoke("Say hello in one line")
print(reply.content)
```

Run: `uv run main.py`

Switching AI company = change only the one model line.

Docs: [Models](https://docs.langchain.com/oss/python/langchain/models) · [All providers](https://docs.langchain.com/oss/python/integrations/providers/overview)

---

## 5. Agent with a tool (small example)

An agent = AI that can call your Python functions.

```python
from dotenv import load_dotenv
from langchain.agents import create_agent

load_dotenv()

def get_weather(city: str) -> str:
    """Get weather for a city."""   # AI reads this text, keep it clear
    return f"It is sunny in {city}"

agent = create_agent(
    model="google_genai:gemini-2.5-flash",
    tools=[get_weather],
    system_prompt="You are a helpful assistant.",
)

result = agent.invoke({"messages": [{"role": "user", "content": "Weather in Surat?"}]})
print(result["messages"][-1].content)
```

Docs: [Quickstart](https://docs.langchain.com/oss/python/langchain/quickstart) · [Agents](https://docs.langchain.com/oss/python/langchain/agents) · [Tools](https://docs.langchain.com/oss/python/langchain/tools)

---

## 6. Everyday commands

| I want to... | Command |
|---|---|
| Run a file | `uv run main.py` |
| Add a package | `uv add package-name` |
| Remove a package | `uv remove package-name` |
| Install all (after clone) | `uv sync` |
| Update one package | `uv lock --upgrade-package package-name` |
| See installed packages | `uv pip list` |
| Format code | `uv run black .` |
| Sort imports | `uv run isort .` |

---

## 7. Common problems

| Problem | Fix |
|---|---|
| `API key not found` | Check `.env` name is exact, and `load_dotenv()` runs **before** the model |
| `ModuleNotFoundError` | `uv add that-package`, run with `uv run` (not plain `python`) |
| `No module named 'tavily'` | Run `uv add tavily-python` for `from tavily import TavilyClient` |
| Wrong Python | Check `.python-version` says `3.12` then `uv sync` |
| `404 model not found` | Model name is wrong/old. Check the provider's model list |
| `429` / quota | Too many requests or no credit. Wait or check billing |
| `503 UNAVAILABLE` | Google's model is busy. Wait and run the command again; the app already retries |
| Temperature ignored | Some models use fixed settings. Remove `temperature` to avoid the warning |

---

## 8. Useful links

- LangChain docs: https://docs.langchain.com/oss/python/langchain/overview
- API reference: https://reference.langchain.com/python/
- LangSmith (see what AI did, debug): https://docs.langchain.com/langsmith/home
- python-dotenv: https://pypi.org/project/python-dotenv/

---

## My Log

> Add new things here (newest on top). One small note + command/code each.

- **2026-12-23** — Project created with uv. Added langchain + OpenAI/Claude/Gemini packages, `.env` for keys.
