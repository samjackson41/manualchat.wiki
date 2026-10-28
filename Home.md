# LangGraph Graph Shape — current state

> **Living document.** This page is the single source of truth for the current
> shape of ManualChat's LangGraph state graph. Any change to the graph must update
> this page in the same change. It mirrors
> [`backend/agent/graph.py`](https://github.com/samjackson41/manualchat/blob/main/backend/agent/graph.py)
> in the [`manualchat`](https://github.com/samjackson41/manualchat) repository.

## Summary

A supervisor loop over one retrieval worker: **`supervisor -> worker -> supervisor
-> ... -> synthesize`**. `supervisor` reads the question and what the worker has
found, then decides whether the worker keeps searching the manual or the graph
synthesizes. `worker` runs the tool loop (calculator plus the three RAG tools).
`synthesize` writes the final markdown answer with `[Page N] (manual <manual_id>)` citations.

The model the user picked (`state["model"]`) selects a tier that fixes a cheap
working model (the routing check and the tool loop) and a strong authoring model
(the answer):

| Tier | Trigger slug | Working model (`sub_model`) | Authoring model (`supervisor_model`) |
|------|--------------|------------------------------|--------------------------------------|
| `fast` | `~deepseek/deepseek-flash-latest` | Flash, `reasoning_effort=low` | Flash, `reasoning_effort=high` |
| `pro` | `~deepseek/deepseek-pro-latest` | Flash, `reasoning_effort=low` | Pro, `reasoning_effort=high` |

`supervisor` and `worker` run on the tier's working model; `synthesize` runs on
the tier's authoring model, so the expensive model is spent only on the answer.
A hop cap (`AGENT_MAX_HOPS`, default 4) forces synthesis when
the supervisor has not stopped, and `AGENT_MAX_TOOL_STEPS` (default 4) bounds the
worker's tool loop.

## Diagram

```mermaid
flowchart TD
    START([START]) --> supervisor

    supervisor["supervisor · supervisor_node()<br/>read the question and the worker's findings;<br/>choose whether to keep searching"]
    supervisor -->|"_route_supervisor(): next == worker"| worker
    supervisor -->|"_route_supervisor(): next == synthesize"| synthesize

    worker["worker · worker_node()<br/>run the tool loop (calculator + the three RAG tools),<br/>injecting the state's vehicle_id"]
    worker --> supervisor

    synthesize["synthesize · synthesize_node()<br/>write the final markdown answer with [Page N]<br/>(manual <manual_id>) citations"]
    synthesize --> END([END])
```

## Nodes

| Node | Function | What it does |
|------|----------|--------------|
| `supervisor` | `supervisor_node()` | Reads the question and the worker's findings, then routes to `worker` for more search or to `synthesize`. It always gathers at least once and forces synthesis at the hop cap. The routing check is a cheap two-way decision, so it runs on the tier's working model and effort. |
| `worker` | `worker_node()` | Runs the tool loop: it offers `TOOL_SCHEMAS` and calls the model with the calculator and the three RAG tools, merging the state's `vehicle_id` into every tool that takes it. It records its last text turn as a findings block. When streaming, it emits a `tool_call` event before each tool runs and a `tool_result` event after. Runs on the tier's working model and effort. |
| `synthesize` | `synthesize_node()` | Writes the final markdown answer with `[Page N] (manual <manual_id>)` citations from the gathered findings. Runs on the tier's authoring model and effort, so the expensive model is spent only on the answer. When `state["stream"]` is true it calls `llm.stream_chat()` and emits each content delta through the custom stream writer. |

## Edges

| From | To | Kind | Condition |
|------|----|------|-----------|
| `START` | `supervisor` | static | always |
| `supervisor` | `worker` | conditional | `_route_supervisor()` returns `"worker"` when `state["next"]` is `"worker"` |
| `supervisor` | `synthesize` | conditional | `_route_supervisor()` returns `"synthesize"` otherwise |
| `worker` | `supervisor` | static | always (forms the loop) |
| `synthesize` | `END` | static | always |

## Tools available

The model sees the OpenAI function-calling schemas in `TOOL_SCHEMAS`; when it
chooses a tool, the `worker` node runs the matching executor from `TOOL_REGISTRY`
(both defined in `backend/tools.py`).

| Tool | Parameters | What it does |
|------|------------|--------------|
| `calculator` | `expression: string` | Safely evaluates a simple arithmetic expression (`+ - * / // % **` and parentheses) via a whitelisted AST walk — no `eval()`. Returns the numeric result, or an error string for unsupported syntax. |
| `search_manual` | `query: string`, `manual_id: string?`, `top_k: integer?` | Calls `retrieval.search` and returns reranked chunks with page citations. `top_k` maps to the retrieval `top_n` (default `retrieval_top_n`). The `vehicle_id` is injected from state, not exposed to the model. |
| `extract_specs` | `subject: string`, `manual_id: string?` | Reads `tables.json` for the vehicle's enabled manuals, matches the subject against table captions and row labels, and returns the matched rows verbatim, each with its `manual_id` and `page_number` (an empty list when nothing matches; disabled manuals are skipped). The `vehicle_id` is injected from state. |
| `get_page_text` | `page_numbers: integer[]`, `manual_id: string` | Reads the full, unchunked text of each requested physical page from `page_text/page_NNNN.txt`. The `vehicle_id` is injected from state. |

The three RAG tools use real retrieval (IMPLEMENTATION Task 4). Their executor
bodies call `backend.retrieval` or read a manual's ingest output from disk; the
tool schemas and output contracts are unchanged. `extract_specs` reads
`tables.json` directly (a deliberate POC deviation from DECISIONS L1's
in-Qdrant table retrieval); it keeps values verbatim and moves to the
`is_table` search path when the spec ledger lands.

## State — `AgentState`

| Field | Type | Merger | Purpose |
|-------|------|--------|---------|
| `messages` | `list[BaseMessage]` | `add_messages` | The conversation; node outputs are merged in. |
| `model` | `str` | plain assignment | Per-request model override (DECISIONS M3). It selects the tier. |
| `vehicle_id` | `str \| None` | plain assignment | Scopes the conversation to one vehicle (SPECIFICATION §6). The `worker` node injects this value into every tool that takes a `vehicle_id` parameter; the tool schemas do not expose it to the model. |
| `stream` | `bool` | plain assignment | When true, the `synthesize` node streams the answer and the `worker` node streams its tool calls — each content delta and tool event goes through the custom stream writer, consumed by `POST /chat/stream`. Supervisor and worker reasoning text is internal and is not streamed. |
| `gathered` | `list[str]` | `operator.add` | One findings block per worker hop, so the supervisor sees what the worker has found. |
| `next` | `str` | plain assignment | The supervisor's routing decision: `worker` or `synthesize`. |
| `hops` | `int` | plain assignment | Counts worker runs; the supervisor forces synthesis at `AGENT_MAX_HOPS`. |

## How the shape evolves

- **Landed** — the system prompt (a leading `system` message before the worker
  call) and the RAG tools (registered in `TOOL_SCHEMAS`/`TOOL_REGISTRY`, with
  `vehicle_id` injected from state). The supervisor/worker/synthesize topology
  and the tiered models replaced the earlier single loop (DECISIONS A1, M1).
- **Memory (next)** — add a `summary` field plus a compaction node, and a
  checkpointer (`InMemorySaver` now, `RedisSaver` later). This is the change
  that grows the graph (MEMORY_DESIGN §4-5).

## Keeping this page current

1. Open `backend/agent/graph.py` and read `build_graph()`.
2. Compare the `Diagram`, `Nodes`, `Edges`, and `State` sections above.
3. Update this page in the same commit/PR as any graph change.

## Related pages

[Accuracy eval set](Accuracy-Eval-Set) holds the fixed question set for accuracy
testing.
