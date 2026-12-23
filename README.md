# langchain-course2

My LangChain learning project. Read **[GUIDE.md](GUIDE.md)** for setup steps, commands and links.
# LangChain quick start

Short setup notes for this project and future LangChain projects.

## Start a new project

Install [uv](https://docs.astral.sh/uv/), then run:

```bash
mkdir my-langchain-app
cd my-langchain-app
uv init --no-package
uv add langchain langchain-openai python-dotenv
```

In this existing project, skip `uv init`. Add or remove packages with `uv add package-name` and `uv remove package-name`.

## Add your OpenAI key

Put your key in a `.env` file:

```text
OPENAI_API_KEY=your-key-here
```

Keep `.env` private. Make sure `.env` and `.venv/` are in `.gitignore`; they are already ignored in this project.

## Try a model

Replace the contents of `main.py` with this example, then run `uv run main.py`:

```python
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI

load_dotenv()
model = ChatOpenAI(model="gpt-4o-mini")
reply = model.invoke("Say hello in one sentence.")
print(reply.content)
```

This example sends a request to OpenAI, so it needs a working API key and a model available to your account.

## Use another model provider

Add the integration you need:

```bash
uv add langchain-anthropic
uv add langchain-google-genai
uv add langchain-ollama
```

Ollama also needs to be installed and running on your computer.

## Official guides

- [LangChain Python quickstart](https://docs.langchain.com/oss/python/langchain/quickstart)
- [OpenAI integration](https://docs.langchain.com/oss/python/integrations/chat/openai)
- [Anthropic integration](https://docs.langchain.com/oss/python/integrations/chat/anthropic)
- [uv projects](https://docs.astral.sh/uv/guides/projects/)
