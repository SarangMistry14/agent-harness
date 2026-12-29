# Agent Harness

My progress learning to build AI agents, from a hand-written agent loop up to agent frameworks. Each version adds one new idea, and I'll add projects here as I work on them.

## Versions

| Version | Built with | What it does |
| --- | --- | --- |
| [v0](previous-versions/v0.py) | From scratch | Basic chat loop with a local LLM |
| [v1](previous-versions/v1.py) | From scratch | Adds tools to list and read files, with one round of tool calls per message |
| [v2](previous-versions/v2.py) | From scratch | Adds a write tool and a full agent loop that keeps calling tools until the task is done |
| [v3](previous-versions/v3.ipynb) | OpenAI Agents SDK | Digital twin that answers questions about my background and logs the ones it can't answer |
| [v4](previous-versions/v4.ipynb) *(in progress)* | OpenAI Agents SDK | Orchestrates multiple agents: several run in parallel, then another picks the best answer and sends a push notification |

## Setup

Requires Python 3.10+ and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
```

**v0 to v2** run on a local model through [Ollama](https://ollama.com). Start Ollama and set `MODEL` in the script to a model you have, then run:

```bash
uv run previous-versions/v2.py
```

**v3 and v4** are notebooks that use the OpenAI API. Open them in Jupyter or VS Code, with a `.env` file in the project root:

```
OPENAI_API_KEY=...

# v4 push notifications
PUSHOVER_USER=...
PUSHOVER_TOKEN=...
```

v3 also needs your own `linkedin.pdf` and `summary.txt` in `previous-versions/data/`, which is not committed.
