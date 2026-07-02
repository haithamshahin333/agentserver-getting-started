# Getting Started with LangGraph using the LangGraph CLI + uv

A step-by-step guide to go from an **empty folder** to a **running LangGraph project**, using
the **LangGraph CLI** to scaffold/run and **`uv`** to manage your Python environment and
dependencies.

> **TL;DR** — Install `uv`, then either let the CLI scaffold a project for you
> (`langgraph new … --template new-langgraph-project-python`) or build one by hand
> (`uv init --package`). In both cases you end up with a `langgraph.json` config, a graph
> module, and a `.env`, and you run it locally with `uv run langgraph dev` — which starts a
> local Agent Server at `http://127.0.0.1:2024` plus LangGraph Studio.

---

## Mental model: two tools, two jobs

| Tool | What it does for you |
|------|----------------------|
| **`uv`** | Manages the Python interpreter, the virtual environment, and your dependencies (a fast drop-in for `pip` + `venv` + `pip-tools`). It reads/writes `pyproject.toml` and locks versions in `uv.lock`. |
| **LangGraph CLI** (`langgraph`) | Scaffolds projects (`langgraph new`), runs a local **Agent Server** with hot reload (`langgraph dev`), and later builds/deploys it (`langgraph build` / `up` / `deploy`). It reads **`langgraph.json`** to know which graphs to serve and what to install. |

They compose cleanly: `uv` owns the environment; you run the CLI *inside* that environment with `uv run langgraph …`.

---

## uv & uvx in 60 seconds

**`uv`** is a fast (Rust-based) all-in-one Python package & project manager from Astral — it
folds together the jobs of `pip`, `venv`, `pipx`, and `pyenv`. **`uvx`** is one of its
subcommands. Two files anchor a uv project: **`pyproject.toml`** (what you *declare* you depend
on) and **`uv.lock`** (the exact, fully-resolved lockfile uv generates so installs are reproducible).

| Command | What it does |
|---------|--------------|
| **`uvx <tool>`** | Run a CLI tool from PyPI in a throwaway, isolated env — **nothing added to your project**. Alias for `uv tool run`; think `npx`. (We use it for `langgraph new`.) |
| **`uv init` / `uv init --package`** | Create a new project. `--package` makes it an installable, `src/`-layout package. |
| **`uv add` / `uv remove`** | Add/remove a dependency (edits `pyproject.toml` + updates the lock). `--dev` for dev-only deps. |
| **`uv sync`** | Create `.venv` if needed and install exactly what the lockfile specifies. |
| **`uv run <cmd>`** | Run a command *inside* the project's venv, auto-syncing first (e.g. `uv run langgraph dev`) — no manual `activate`. |
| **`uv python install/list/pin`** | Manage Python interpreter versions (replaces `pyenv`). |
| **`uv pip …`** | A lower-level, pip-compatible interface (`uv pip install <pkg>`) when you want pip semantics at uv speed. |
| **`uv tool install <tool>`** | Install a CLI tool *persistently* on your PATH (like `pipx install`) — the durable cousin of `uvx`. |

**Two distinctions people trip on:**

- **`uvx` vs `uv run`** — `uvx` runs a tool in an isolated env unrelated to your project (great
  for one-off scaffolding like `langgraph new`); `uv run` runs *inside your project's* env using
  *your* dependencies (what you want for `langgraph dev`).
- **`uvx` vs `uv tool install`** — `uvx` = run once, don't keep it; `uv tool install` = keep it
  on your PATH permanently.

Full reference: <https://docs.astral.sh/uv/>

---

## Prerequisites

1. **Python 3.11+.** LangChain/LangGraph 1.0 supports Python 3.10+, but **the LangGraph CLI
   requires Python ≥ 3.11.** `uv` can install a suitable Python for you (`uv python install 3.12`).
2. **`uv`** — the Astral package manager. Install it once:
   ```bash
   # macOS / Linux
   curl -LsSf https://astral.sh/uv/install.sh | sh
   # or, if you already have Homebrew:
   brew install uv
   ```
   Verify: `uv --version`
3. **A LangSmith API key** (free) — used by the dev server and for tracing.
   Get one at <https://smith.langchain.com/settings>. You'll put it in `.env` (see below), **never** in source.

---

## Path A — Let the CLI scaffold it (recommended, fastest)

This is the official quickstart. It gives you a correct, installable project layout with a
working single-node graph you can extend.

### 1. Scaffold from the template

You don't even have to install the CLI first — `uvx` runs it ephemerally:

```bash
uvx --from langgraph-cli@latest langgraph new ./my-agent --template new-langgraph-project-python
cd my-agent
```

> Omit `--template` to get an **interactive menu** of available templates:
> `uvx --from langgraph-cli@latest langgraph new ./my-agent`

The template contains: `pyproject.toml`, a graph module (e.g. `src/agent/graph.py`),
`langgraph.json`, and a `.env.example`.

### 2. Install dependencies into a uv-managed venv

```bash
uv sync
```

`uv sync` reads `pyproject.toml`, creates `.venv/`, and installs the project (including the
LangGraph CLI’s `inmem` extra that the template pins as a dev dependency). To also install
dev/test deps and refresh to latest allowed versions: `uv sync --dev -U`.

### 3. Create your `.env`

```bash
cp .env.example .env
```

Then edit `.env` and fill in **placeholder** keys with your real values:

```dotenv
LANGSMITH_API_KEY=lsv2...your-key...
# add a model provider key if your graph calls an LLM, e.g.:
OPENAI_API_KEY=sk-...your-key...
```

> 🔐 **Keep secrets out of source.** `.env` holds real credentials — it should be
> git-ignored (the template already ignores it). Never hardcode keys into `graph.py` or
> `langgraph.json`; the server reads them from the environment at runtime.

### 4. Run the local dev server

```bash
uv run langgraph dev
```

You'll see:

```
- 🚀 API:        http://127.0.0.1:2024
- 🎨 Studio UI:  https://smith.langchain.com/studio/?baseUrl=http://127.0.0.1:2024
- 📚 API Docs:   http://127.0.0.1:2024/docs
```

- Open the **Studio UI** link to visually run and debug your graph.
- Hot reload is on — edit `graph.py` and the server reloads.
- On **Safari**, use `uv run langgraph dev --tunnel` (Safari blocks localhost connections).

> ⚠️ `langgraph dev` is an **in-memory, no-auth** server for local development only. Do not
> expose it to the public internet — anyone who can reach it can invoke your agent.

Skip to [**Test the running server**](#test-the-running-server) to send it a request.

---

## Path B — Build one by hand from an empty folder

Use this when you want to understand the anatomy, or you're adding LangGraph to an existing
project rather than starting from a template.

### 1. Initialize a uv project (as a package)

```bash
uv init --package my-agent
cd my-agent
```

`--package` gives you an **installable** project with a `[build-system]` and a `src/` layout
(`src/my_agent/`). That matters because `langgraph.json` will declare `"dependencies": ["."]`,
which tells the CLI to install the current directory as a local package.

### 2. Add dependencies

```bash
# The framework + the CLI (with the in-memory dev-server extra)
uv add "langgraph>=1.0,<2.0"
uv add "langgraph-cli[inmem]"          # provides the `langgraph dev` command

# If you're using LangChain agents / a model provider, add those too:
uv add "langchain>=1.0,<2.0" "langchain-core>=1.0,<2.0"
uv add langchain-openai                # or langchain-anthropic, langchain-google-genai, …

# Optional: the client SDK for testing the server, and tracing
uv add langgraph-sdk "langsmith>=0.3.0"
```

> Tip: make the CLI a *dev* dependency so it isn't shipped to production:
> `uv add --dev "langgraph-cli[inmem]"`.

### 3. Write a minimal graph

`src/my_agent/graph.py`:

```python
from typing import TypedDict

from langgraph.graph import StateGraph, START, END


class State(TypedDict):
    message: str


def say_hello(state: State) -> State:
    return {"message": f"Hello, you said: {state['message']}"}


# `graph` is the compiled graph the CLI will serve — note this variable name.
graph = (
    StateGraph(State)
    .add_node("say_hello", say_hello)
    .add_edge(START, "say_hello")
    .add_edge("say_hello", END)
    .compile()
)
```

#### Alternative: a minimal *agent* with `create_agent`

If you want an actual LLM agent (a tool-calling loop) instead of a hand-wired node, use
LangChain's `create_agent` — it returns a **compiled graph** you export exactly the same way. This
produces a **messages-based** graph, so it takes `input={"messages": [...]}` and plugs straight
into the React `useStream` hook / Agent Chat UI (see [Consuming the agent](#consuming-the-agent)).

First add a model provider + key (already in steps 2 and 5 — e.g. `langchain-openai` +
`OPENAI_API_KEY` in `.env`), then replace `src/my_agent/graph.py` with:

```python
from langchain.agents import create_agent


def get_weather(location: str) -> str:
    """Return the weather for a location."""
    return f"It's always sunny in {location}."


# create_agent(...) returns a compiled graph — export it as `graph` so the SAME
# langgraph.json (`graph.py:graph`) keeps working, no config change needed.
graph = create_agent(
    model="openai:gpt-4o-mini",  # any provider:model, e.g. "anthropic:claude-sonnet-4-5"
    tools=[get_weather],
    system_prompt="You are a helpful assistant.",
)
```

Because the state is now a message list, invoke it with a `messages` payload (e.g. via the
`client.py` from earlier):

```python
client.runs.wait(
    None, "agent",
    input={"messages": [{"role": "user", "content": "what's the weather in sf?"}]},
)
```

### 4. Write `langgraph.json`

At the project root:

```json
{
  "dependencies": ["."],
  "graphs": {
    "agent": "./src/my_agent/graph.py:graph"
  },
  "env": ".env",
  "python_version": "3.11"
}
```

- **`dependencies`** *(required)* — array. `"."` installs the current directory as a package;
  you can also point at a subdir containing `pyproject.toml`/`requirements.txt`, or name PyPI packages.
- **`graphs`** *(required)* — maps each **graph/assistant ID** (here `"agent"`) to
  `path/to/file.py:variable`, where the variable is a `CompiledStateGraph` (or a factory
  function returning one). This ID is what you pass as `assistant_id` when calling the API.
- **`env`** — path to your `.env` file (or an inline mapping).
- **`python_version`** — `"3.11"`, `"3.12"`, or `"3.13"` (default `3.11`).
- Other optional keys: `auth`, `store` (semantic search / TTL), `ui`, `base_image`, `image_distro`.

### 5. Create `.env`

```dotenv
LANGSMITH_API_KEY=lsv2...your-key...
OPENAI_API_KEY=sk-...your-key...
```

Add `.env` to `.gitignore` so credentials never get committed.

### 6. Sync and run

```bash
uv sync
uv run langgraph dev
```

Same output as Path A — Agent Server on `:2024` plus Studio.

---

## Test the running server

With `langgraph dev` running in one terminal, invoke the agent from another.

> ⚠️ **Your `input` keys must match your graph's state schema.** The
> `new-langgraph-project-python` template's state uses a **`changeme`** field (not `messages`),
> so the examples below send `{"changeme": "..."}` with `stream_mode="values"`. A messages-based
> / chat agent (e.g. one built with `create_agent`, whose state is a message list) would instead
> take `input={"messages": [{"role": "human", "content": "..."}]}` with
> `stream_mode="messages-tuple"`. Match the shape to *your* graph.

**cURL:**
```bash
curl -s --request POST \
  --url "http://localhost:2024/runs/stream" \
  --header 'Content-Type: application/json' \
  --data '{
    "assistant_id": "agent",
    "input": { "changeme": "hello from curl" },
    "stream_mode": "values"
  }'
```

**Python SDK** (`uv add langgraph-sdk`):
```python
from langgraph_sdk import get_sync_client

client = get_sync_client(url="http://localhost:2024")

for chunk in client.runs.stream(
    None,                       # threadless run
    "agent",                    # the graph ID from langgraph.json
    input={"changeme": "hello from the langgraph client sdk"},
    stream_mode="values",
):
    print(chunk.event, chunk.data)
```

Expected output — the template's `call_model` node rewrites `changeme`:

```
metadata  {'run_id': '...', 'attempt': 1}
values    {'changeme': 'hello from the langgraph client sdk'}
values    {'changeme': 'output from call_model. Configured with None'}
```

(“Configured with None” because we didn't pass a `context`; pass
`context={"my_configurable_param": "…"}` to the `stream()` call to populate it.)

> The `assistant_id` / second argument (`"agent"`) must match a key in your
> `langgraph.json` `graphs` map.

### The full standalone client script

The snippet above is the loop form. Here's the **most basic complete client** — save it as
`client.py` at your project root and run it while the dev server is up. `runs.wait(...)` is the
one-shot form: it runs the graph and returns the final state (no streaming loop).

```python
# client.py
from langgraph_sdk import get_sync_client

# Connect to the local `langgraph dev` server.
client = get_sync_client(url="http://localhost:2024")

# Invoke the "agent" graph (the id from langgraph.json), threadless, wait for the final state.
# Input keys must match the graph's state schema — this template's state uses `changeme`.
result = client.runs.wait(
    None,
    "agent",
    input={"changeme": "hello from the client"},
)

print(result)
```

Run it in **two terminals**:

```bash
# terminal 1 — start the dev server
uv run langgraph dev

# terminal 2 — add the SDK (once), then run the client
uv add langgraph-sdk
uv run python client.py
```

Expected output (the template's `call_model` node rewrites `changeme`):

```
{'changeme': 'output from call_model. Configured with None'}
```

> This client talks to the local, no-auth `langgraph dev` endpoint. A deployed server needs an
> API key / auth headers — keep those in the environment, never hardcoded in the script.

---

## Consuming the agent

`langgraph dev` exposes a standard Agent Server REST API (`/runs`, `/threads`, `/assistants`, …).
You can call it raw, but the SDKs and React bindings wrap it for you.

### Client SDKs (backend / scripts)

| Language | Package | Entry point | Docs |
|----------|---------|-------------|------|
| Python | `langgraph-sdk` | `get_client` / `get_sync_client` | [LangGraph Python SDK](https://docs.langchain.com/langsmith/langgraph-python-sdk) · [API reference](https://docs.langchain.com/oss/python/reference/langgraph-python) |
| JS / TS | `@langchain/langgraph-sdk` | `new Client()` | [LangGraph JS/TS SDK](https://docs.langchain.com/langsmith/langgraph-js-ts-sdk) · [API reference](https://docs.langchain.com/oss/javascript/reference/langgraph-javascript) |

- All SDKs + CLI at a glance: [SDKs & CLI overview](https://docs.langchain.com/langsmith/deploy-reference-overview)
- Call a deployed graph as if it were local: [RemoteGraph](https://docs.langchain.com/langsmith/remote-graph)

(The `client.py` above uses the Python SDK.)

**JS/TS — stream a run (Node).** Install the SDK (`npm install @langchain/langgraph-sdk`), save as
`client.mjs` (ESM — `"type": "module"` in `package.json`), and run with `node client.mjs` while the
server is up:

```js
import { Client } from "@langchain/langgraph-sdk";

const client = new Client({ apiUrl: "http://localhost:2024" });

// Stream the run — each event arrives as it's produced,
// unlike client.runs.wait(...) which returns only the final state.
const stream = client.runs.stream(
  null,        // threadless run
  "agent",     // graph id from langgraph.json
  {
    input: { changeme: "hello from the JS client" },
    streamMode: "values",
  },
);

for await (const chunk of stream) {
  console.log(chunk.event, JSON.stringify(chunk.data));
}
```

Output (streamed event-by-event):

```
metadata {"run_id":"...","attempt":1}
values {"changeme":"hello from the JS client"}
values {"changeme":"output from call_model. Configured with None"}
```

> For a messages-based agent (the `create_agent` variant), stream with
> `input: { messages: [{ role: "user", content: "..." }] }` and `streamMode: "messages-tuple"`.

### React UI — `useStream` hook + Agent Chat UI

For a browser UI, LangChain ships a React hook, **`useStream`**, that manages thread lifecycle,
run submission, streaming, and state for you. There's also a prebuilt chat app you can just point
at your server.

**Option 1 — prebuilt [Agent Chat UI](https://docs.langchain.com/oss/javascript/langgraph/ui)** (fastest):
a Next.js chat app. Run it, then enter your Graph ID (`agent`) and server URL (`http://localhost:2024`).

```bash
npx create-agent-chat-app --project-name my-chat-ui
cd my-chat-ui && pnpm install && pnpm dev
```
Repo: <https://github.com/langchain-ai/agent-chat-ui> · hosted: <https://agentchat.vercel.app>

**Option 2 — build your own with `useStream`:**

```tsx
import { useStream } from "@langchain/react"; // also exported from "@langchain/langgraph-sdk/react"

function Chat() {
  const stream = useStream({
    apiUrl: "http://localhost:2024",
    assistantId: "agent", // graph id from langgraph.json
  });

  return (
    <div>
      {stream.messages.map((m) => (
        <div key={m.id}>{String(m.content)}</div>
      ))}
      <button
        onClick={() => stream.submit({ messages: [{ type: "human", content: "hi" }] })}
      >
        Send
      </button>
    </div>
  );
}
```

- Why/how (overview): [Frontend SDKs overview](https://docs.langchain.com/oss/javascript/langchain/frontend/overview)
- `useStream` API reference: <https://reference.langchain.com/javascript/langchain-react/index/useStream>
- Server-driven UI components (generative UI): [Generative UI in React](https://docs.langchain.com/langsmith/generative-ui-react) (`useStreamContext`, `@langchain/langgraph-sdk/react-ui`)
- Same hook exists for Vue/Svelte (`useStream`) and Angular (`injectStream`).

> ⚠️ **`useStream` and Agent Chat UI target messages-based (chat) agents** — they render
> `stream.messages`. The starter template's graph uses a `changeme` state with **no messages**,
> so there's nothing chat-shaped to render until you swap in a messages-based agent (e.g. one
> built with `create_agent`, whose state is a message list). For non-message state, use the raw
> client SDK.
> 🔐 **Never ship a LangSmith / deployment API key to the browser.** For deployed servers, proxy
> requests through your own backend with a custom `fetch` and keep the key server-side.

---

## What to install — quick reference

| Package | Why | Version guidance |
|---------|-----|------------------|
| `langgraph-cli[inmem]` | The `langgraph` command + the in-memory dev server (`langgraph dev`). The `[inmem]` extra is **required** for `dev`. | latest; often a **dev** dependency |
| `langgraph` | The graph framework (`StateGraph`, etc.) | `>=1.0,<2.0` |
| `langchain`, `langchain-core` | Only if you use LangChain agents/utilities | `>=1.0,<2.0` |
| `langchain-openai` (or `-anthropic`, `-google-genai`, …) | Your model provider integration | latest |
| `langsmith` | Tracing / observability (often pulled in transitively) | `>=0.3.0` |
| `langgraph-sdk` | Client to call the running server (testing) | latest |

Plain `pip` equivalents, if you're not using `uv`:
```bash
pip install -U "langgraph-cli[inmem]"        # dev server
pip install -e .                              # install your project
langgraph dev
```

---

## `uv` cheat sheet

| Command | What it does |
|---------|--------------|
| `uv init --package my-agent` | New installable project (`pyproject.toml` + `src/` layout) |
| `uv add <pkg>` / `uv add --dev <pkg>` | Add a runtime / dev dependency (updates `pyproject.toml` + lock) |
| `uv remove <pkg>` | Remove a dependency |
| `uv sync` / `uv sync --dev -U` | Install everything from the lock into `.venv/` (optionally dev + upgraded) |
| `uv run <cmd>` | Run a command inside the project venv (e.g. `uv run langgraph dev`) |
| `uv python install 3.12` | Install a Python version |
| `uvx --from <pkg> <cmd>` | Run a tool ephemerally without installing it (used for `langgraph new`) |

---

## Other LangGraph CLI commands (for later)

| Command | Purpose |
|---------|---------|
| `langgraph dev` | Local in-memory dev server, hot reload, no Docker. **Use this while developing.** |
| `langgraph build` | Build a Docker image of your Agent Server. |
| `langgraph up` | Run the server locally in Docker (needs Docker running; LangSmith key). |
| `langgraph dockerfile` | Emit a Dockerfile derived from `langgraph.json` for custom builds. |
| `langgraph deploy` | Build + deploy directly to LangSmith Deployment. |

---

## Docker: base image & generating a Dockerfile

When you're ready to containerize, the CLI turns your `langgraph.json` into a Dockerfile / image —
you don't hand-write one.

### Choose the base image (`image_distro`)

Set `image_distro` in `langgraph.json` to pick the Linux distro for the base image. **`wolfi`** is
recommended (smaller image, smaller attack surface); the scaffolded template already sets it.
Options: `"debian"` (default), `"wolfi"`, `"bookworm"`, `"bullseye"` — requires `langgraph-cli >= 0.2.11`.

```json
{
  "dependencies": ["."],
  "graphs": { "agent": "./src/agent/graph.py:graph" },
  "env": ".env",
  "python_version": "3.11",
  "image_distro": "wolfi"
}
```

`python_version` + `image_distro` together determine the base tag (`3.11` + `wolfi` →
`langchain/langgraph-api:3.11-wolfi`). To pin an exact base image instead, set `base_image`, e.g.
`"base_image": "langchain/langgraph-server:0.2"`.

### Pull the Dockerfile with the CLI (`langgraph dockerfile`)

`langgraph dockerfile SAVE_PATH` renders a Dockerfile from your config — **no Docker daemon needed**:

```bash
uv run langgraph dockerfile -c langgraph.json Dockerfile
```

Generated from the scaffolded app (note the **`-wolfi`** base tag, straight from `image_distro`) — trimmed:

```dockerfile
FROM langchain/langgraph-api:3.11-wolfi

# -- Adding local package . --
ADD . /deps/app
# -- Installing all local dependencies (uv pip install -e .) --
ENV LANGSERVE_GRAPHS='{"agent": "/deps/app/src/agent/graph.py:graph"}'
WORKDIR /deps/app
```

> Re-run `langgraph dockerfile` whenever you edit `langgraph.json` — the Dockerfile does **not**
> auto-update from the config.

### Or build the image in one step (`langgraph build`)

To skip the intermediate Dockerfile and build an image directly (**requires Docker running**):

```bash
uv run langgraph build -t my-agent            # add e.g. --platform linux/amd64,linux/arm64
```

> 🔐 Keep API keys **out** of the image — they're runtime environment variables (your `.env` /
> the `env` key in `langgraph.json`), never baked into a build layer.

---

## Common gotchas

- **`langgraph: command not found`** → you installed `langgraph-cli` but aren't in the venv.
  Prefix with `uv run` (`uv run langgraph dev`) or activate `.venv`.
- **`langgraph dev` errors about a missing extra** → you installed `langgraph-cli` without
  `[inmem]`. Reinstall: `uv add "langgraph-cli[inmem]"`.
- **Python too old** → the CLI needs **3.11+**. `uv python install 3.12 && uv sync`.
- **Studio won't connect on Safari** → run with `--tunnel`.
- **`dependencies: ["."]` fails to install** → your project isn't an installable package.
  Start it with `uv init --package` (build-system + `src/` layout), or point `dependencies`
  at a dir with a valid `pyproject.toml`.
- **Secrets** → keep them in `.env` (git-ignored). Never commit real keys or paste them into
  `langgraph.json`.

---

## Next steps

- **Deploy:** [Deployment quickstart](https://docs.langchain.com/langsmith/deployment-quickstart)
- **Concepts:** [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
- **Studio:** [LangGraph Studio](https://docs.langchain.com/langsmith/studio)

---

### References

- Run a local server (Python): <https://docs.langchain.com/oss/python/langgraph/local-server>
- LangGraph CLI reference (`dev`, `build`, `up`, `deploy`, config schema): <https://docs.langchain.com/langsmith/cli>
- Local dev & testing (`langgraph dev` vs `up`): <https://docs.langchain.com/langsmith/local-dev-testing>
- `langgraph.json` schema: <https://raw.githubusercontent.com/langchain-ai/langgraph/refs/heads/main/libs/cli/schemas/schema.json>
- uv docs: <https://docs.astral.sh/uv/>
