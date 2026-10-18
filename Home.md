# LangGraph Graph Shape — current state

> **Living document.** This page is the single source of truth for the current
> shape of ManualChat's LangGraph state graph. Any change to the graph must update
> this page in the same change. It mirrors
> [`backend/agent/graph.py`](https://github.com/samjackson41/manualchat/blob/main/backend/agent/graph.py)
> in the [`manualchat`](https://github.com/samjackson41/manualchat) repository.

## Summary

One loop, two nodes: **`chat -> tools -> chat`**. `chat` calls the model with the
registered tool schemas; when the reply asks for a tool call, `tools` executes it
and returns `ToolMessage`s, and the loop repeats until the model answers without a
tool call.

## Diagram

```mermaid
flowchart TD
    START([START]) --> chat

    chat["chat · chat_node()<br/>call LLM with TOOL_SCHEMAS,<br/>append assistant reply"]
    chat -->|"_route(): reply has tool_calls"| tools
    chat -->|"_route(): reply has no tool_calls"| END([END])

    tools["tools · tool_node()<br/>run pending tool calls, injecting the state's<br/>vehicle_id into retrieval tools"]
    tools --> chat
```

## Nodes

| Node | Function | What it does |
|------|----------|--------------|
| `chat` | `chat_node()` | Calls the model with the OpenAI tool schemas (`TOOL_SCHEMAS`) and appends an `AIMessage` (with any requested `tool_calls`) to `messages`. When `state["stream"]` is true it calls `llm.stream_chat()` and emits each content delta through the custom stream writer, then appends the assembled `AIMessage`. |
| `tools` | `tool_node()` | Runs each pending `tool_call` in the last `AIMessage` via `TOOL_REGISTRY`, merging the state's `vehicle_id` into every tool that takes it, and appends one `ToolMessage` per call (including clean errors for unknown tools or bad arguments). |

## Edges

| From | To | Kind | Condition |
|------|----|------|-----------|
| `START` | `chat` | static | always |
| `chat` | `tools` | conditional | `_route()` returns `"tools"` when the last `AIMessage` has `tool_calls` |
| `chat` | `END` | conditional | `_route()` returns `END` when there are no `tool_calls` |
| `tools` | `chat` | static | always (forms the loop) |

## Tools available

The model sees the OpenAI function-calling schemas in `TOOL_SCHEMAS`; when it
chooses a tool, the `tools` node runs the matching executor from `TOOL_REGISTRY`
(both defined in `backend/tools.py`).

| Tool | Parameters | What it does |
|------|------------|--------------|
| `calculator` | `expression: string` | Safely evaluates a simple arithmetic expression (`+ - * / // % **` and parentheses) via a whitelisted AST walk — no `eval()`. Returns the numeric result, or an error string for unsupported syntax. |
| `search_manual` | `query: string`, `vehicle_id: string`, `manual_id: string?`, `top_k: integer?` | Calls `retrieval.search` and returns reranked chunks with page citations. `top_k` maps to the retrieval `top_n` (default `retrieval_top_n`). |
| `extract_specs` | `subject: string`, `vehicle_id: string`, `manual_id: string?` | Reads `tables.json` for the vehicle's enabled manuals, matches the subject against table captions and row labels, and returns the matched rows verbatim (an empty list when nothing matches; disabled manuals are skipped). |
| `get_page_text` | `page_numbers: integer[]`, `manual_id: string`, `vehicle_id: string?` | Reads the full, unchunked text of each requested physical page from `page_text/page_NNNN.txt`. |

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
| `model` | `str` | plain assignment | Per-request model override (DECISIONS M3). |
| `vehicle_id` | `str \| None` | plain assignment | Scopes the conversation to one vehicle (SPECIFICATION §6). The `tools` node overrides the model's `vehicle_id` argument with this value for every tool that takes it. |
| `stream` | `bool` | plain assignment | When true, the `chat` node streams the reply — each content delta goes through the custom stream writer, consumed by `POST /chat/stream`; when false it returns the full reply in one AIMessage. |

## How the shape evolves

- **Landed** — the system prompt (a leading `system` message before the first
  `chat` call) and the RAG tools (registered in `TOOL_SCHEMAS`/`TOOL_REGISTRY`,
  with `vehicle_id` injected from state). Neither added a node.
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
