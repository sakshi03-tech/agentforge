# AgentForge

A minimal Python AI agent framework with direct HTTP providers, sandboxed tools, SQLite memory, DAG planning, and multi-agent handoffs.

[![CI](https://github.com/Rahul1613/agentforge/actions/workflows/ci.yml/badge.svg)](https://github.com/Rahul1613/agentforge/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/Rahul1613/agentforge)](https://github.com/Rahul1613/agentforge/releases)
[![PyPI](https://img.shields.io/pypi/v/agentforge-lite)](https://pypi.org/project/agentforge-lite/)
[![Python](https://img.shields.io/badge/python-3.11%20%7C%203.12-blue.svg)](https://www.python.org/)

<p align="center">
  <img src="assets/demo.gif" alt="AgentForge CLI running a research agent and inspecting its JSONL trace" width="760">
</p>

Terminal session running `agentforge run` with tool calls and inspecting the redacted JSONL trace with `agentforge trace show`.

<details>
<summary>Table of contents</summary>

- [Why this exists](#why-this-exists)
- [Quickstart](#quickstart)
- [Features](#features)
- [Usage](#usage)
- [Comparison](#comparison)
- [How it works](#how-it-works)
- [Configuration reference](#configuration-reference)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Responsible use](#responsible-use)
- [Security and license](#security-and-license)

</details>

## Why this exists

Most Python agent libraries pull in vendor SDKs, deep wrapper layers, and implicit global state before you can run one tool-calling loop. Debugging what the model actually saw, which file it touched, or why a loop stalled often requires reading framework internals. AgentForge keeps the core small: five runtime dependencies (`httpx`, `pydantic`, `pyyaml`, `rich`, `typer`), direct HTTP calls to provider APIs, workspace-sandboxed built-in tools, SQLite FTS5 memory, and redacted JSONL traces written on every run. Every module stays under a few hundred lines so you can read the full execution path in one sitting.

## Quickstart

Install from source in a clean Python 3.11+ virtual environment and verify the CLI:

```bash
git clone https://github.com/Rahul1613/agentforge.git
cd agentforge
python3.12 -m venv .venv
source .venv/bin/activate
pip install -e .
agentforge --help
```

Check your environment, keys, and local memory database:

```bash
agentforge doctor
```

Run a built-in example agent once a provider key or local Ollama server is available:

```bash
export OPENAI_API_KEY=...
agentforge run research "Compare the orbital periods of Mars and Ceres"
```

Or with local Ollama:

```bash
agentforge run research --provider ollama --model qwen2.5:7b "Summarize SQLite FTS5"
```

## Features

- Direct `httpx` providers for OpenAI-compatible chat completions, Anthropic `/v1/messages`, and Ollama `/api/chat`, with no vendor SDK dependencies.
- Shared retry helper with exponential backoff on HTTP 429/5xx, `Retry-After` handling, configurable timeouts, and trimmed error bodies.
- `@tool` decorator generating JSON Schema and Pydantic validation models from Python type hints and Google-style docstrings.
- Built-in tools: workspace-sandboxed filesystem (`read_file`, `list_dir`, `file_info`, optional `write_file`/`move_file`/`make_dir`), guarded `http_get`, AST-based `calc`, MediaWiki Wikipedia search/summary, allowlisted `run_command` (`shell=False`), and SQLite memory `remember`/`recall`.
- Short-term `ConversationBuffer` with token-budget summarization that keeps `tool_calls` paired with their `tool` results.
- Long-term `MemoryStore` backed by SQLite + FTS5 with `bm25` ranking, parameterized queries, and `PRAGMA user_version` migrations.
- Bounded `Agent` loop with concurrent tool execution, `max_steps`, `max_total_tokens`, wall-clock timeout, and repeated-call detection.
- `Planner` and `Executor` with strict JSON DAG validation, cycle rejection, bounded parallel step execution, replanning, and synthesis.
- Multi-agent `Workflow` runner with peer-scoped `handoff`, shared scratchpad tools, ping-pong detection, and `max_handoffs`.
- Async `EventBus` and `JsonlTracer` writing redacted per-run JSONL files inspected via `agentforge trace show <run_id>`.

## Usage

### 1. Define and call a custom tool

```python
import asyncio
from agentforge import ToolCall, tool

@tool
def multiply(a: int, b: int) -> int:
    """Multiply two integers.

    Args:
        a: First integer.
        b: Second integer.
    """
    return a * b

result = asyncio.run(multiply.execute(ToolCall(id="1", name="multiply", arguments={"a": 6, "b": 7})))
print(result.content)
```

### 2. Store and search long-term memory

```python
from agentforge import MemoryStore

store = MemoryStore(":memory:")
store.add("Use pytest -q for unit tests", agent="coder", tags=["testing"])
store.add("SQLite FTS5 supports bm25 ranking", agent="research", tags=["sqlite"])
print([r.text for r in store.search("sqlite bm25", agent="research", limit=3)])
store.close()
```

List saved memory IDs and delete a single record from the CLI:

```bash
agentforge memory list
agentforge memory delete 42
```

See [Memory](docs/memory.md) for database configuration and command behavior.

### 3. Evaluate safe arithmetic without `eval`

```python
from agentforge.tools.builtin.calc import safe_eval

print(safe_eval("sqrt(144) + 2 ** 5"))
```

### 4. Run a multi-agent workflow from YAML

```bash
agentforge config validate examples/research/agent.yaml
agentforge config validate examples/workflow/workflow.yaml --workflow
agentforge workflow run examples/workflow/workflow.yaml "Write a factual note on SQLite FTS5"
```

Inspect the recorded handoffs afterward:

```bash
agentforge trace list
agentforge trace show <trace_id>
agentforge trace export <trace_id>
agentforge trace export <trace_id> --output trace.md
```

## Comparison

Last checked: `2026-12-13`. Only facts verified from public documentation or source metadata are listed.

| Aspect | AgentForge | PydanticAI | LangGraph | CrewAI |
| --- | --- | --- | --- | --- |
| Primary runtime model | Async tool loop, DAG planner, handoff workflow | Typed agent loop | Stateful graph execution | Role-based multi-agent crews |
| Direct HTTP without vendor SDKs | Yes (`httpx`) | Uses provider SDKs | Uses LangChain ecosystem | Uses LiteLLM / SDKs |
| Built-in SQLite FTS5 memory | Yes (`MemoryStore`) | No (external) | Checkpointers (separate packages) | Separate memory integrations |
| Workspace-sandboxed fs + allowlisted shell | Built in | External / custom | External / custom | External / custom |
| Redacted JSONL trace CLI | Built in (`trace show`) | Logfire integration | LangSmith integration | External / custom |
| License | MIT | MIT | MIT | MIT |

## How it works

```mermaid
flowchart LR
    CLI[CLI / Python API] --> CFG[YAML Config]
    CFG --> A[Agent Loop]
    CFG --> P[Planner / Executor]
    CFG --> W[Multi-Agent Workflow]
    A --> PR[Providers: OpenAI-compat / Anthropic / Ollama]
    A --> TR[ToolRegistry & Built-ins]
    A --> MEM[Short-term Buffer & SQLite FTS5]
    P --> A
    W --> A
    A --> EV[EventBus]
    EV --> JSONL[JSONL Tracer]
```

Configuration files are validated with Pydantic before constructing any provider or tool. `Agent.run` executes the model loop, invokes independent tool calls concurrently, checks step/token/time limits, and emits events to `EventBus`. `Executor` wraps `Agent` with a validated DAG planner and synthesis pass. `Workflow` attaches `handoff` and scratchpad tools to each member agent and enforces `max_handoffs` and ping-pong detection. `JsonlTracer` subscribes to the event bus, redacts secret keys and token patterns recursively, and writes one JSONL file per run.

## Configuration reference

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | required | Agent identifier used in traces and memory scoping. |
| `description` | `str` | `""` | Short summary shown by `agentforge agents list`. |
| `provider` | `str` or object | `"openai_compat"` | Provider name (`openai_compat`, `anthropic`, `ollama`) or `ProviderConfig`. |
| `model` | `str` | required | Model name passed to the provider API. |
| `system_prompt` | `str` | required | System instruction prepended to conversations. |
| `tools` | `list[str]` | `[]` | Names of built-in tools enabled for this agent. |
| `mode` | `"direct" \| "planned"` | `"direct"` | Tool loop mode or DAG planner-executor mode. |
| `limits.max_steps` | `int` | `12` | Maximum model steps per run. |
| `limits.max_total_tokens` | `int` | `50000` | Token budget for a run. |
| `limits.timeout_seconds` | `float` | `120.0` | Wall-clock timeout for a run. |
| `limits.tool_timeout_seconds` | `float` | `30.0` | Per-tool execution timeout. |
| `limits.max_tool_output_chars` | `int` | `8000` | Truncation limit for tool outputs. |
| `memory.short_term_budget` | `int` | `12000` | Token threshold that triggers buffer summarization. |
| `memory.keep_last_turns` | `int` | `4` | Recent message groups kept intact during compaction. |
| `memory.long_term` | `bool` | `false` | Enables `MemoryStore` and memory tools. |
| `memory.auto_recall` | `bool` | `false` | Searches memory before the first call and injects matches. |
| `memory.recall_limit` | `int` | `5` | Maximum recalled notes injected. |
| `memory.db_path` | `str \| null` | `null` | Overrides `~/.agentforge/memory.db`. |
| `workspace` | `str \| null` | `null` | Root directory for filesystem and shell tools. |
| `allow_write` | `bool` | `false` | Registers `write_file`, `move_file`, and `make_dir`. |
| `allow_private_http` | `bool` | `false` | Allows private/loopback IPs in `http_get`. |
| `allowed_commands` | `list[str]` | `[]` | Prefix allowlist for `run_command`. |
| `max_replans` | `int` | `2` | Maximum replan attempts after a step failure. |
| `max_parallel_steps` | `int` | `3` | Concurrency cap for ready DAG steps. |

## Roadmap

- [ ] Streaming responses in `OpenAICompatProvider`, `AnthropicProvider`, and `OllamaProvider` ([issues](https://github.com/Rahul1613/agentforge/issues))
- [ ] Per-step token budgets in `Executor` ([issues](https://github.com/Rahul1613/agentforge/issues))
- [ ] Optional MCP tool adapter ([issues](https://github.com/Rahul1613/agentforge/issues))
- [x] Export traces to Markdown summary reports ([issues](https://github.com/Rahul1613/agentforge/issues))

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, style, and pull request checks. New contributors can look for issues labeled [`good first issue`](https://github.com/Rahul1613/agentforge/labels/good%20first%20issue).

## Responsible use

Keep `allow_write: false` and `allow_private_http: false` unless a task explicitly requires them. Restrict `allowed_commands` to the smallest prefix set needed, and review any generated move plan in dry-run mode before passing `--apply`. Do not place API keys in YAML configs or commit `.env` files.

## Security and license

Report vulnerabilities privately using [SECURITY.md](SECURITY.md). Licensed under the [MIT License](LICENSE).

## Star history

[![Star History Chart](https://api.star-history.com/svg?repos=Rahul1613/agentforge&type=Date)](https://star-history.com/#Rahul1613/agentforge&Date)

If this saved you time, a star helps others find it.
