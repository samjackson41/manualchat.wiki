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

    tools["tools · tool_node()<br/>run pending tool calls from last AI message,<br/>append one ToolMessage each"]
    tools --> chat
```

## Nodes

| Node | Function | What it does |
|------|----------|--------------|
| `chat` | `chat_node()` | Calls `llm.chat()` with the OpenAI tool schemas (`TOOL_SCHEMAS`) and appends an `AIMessage` (with any requested `tool_calls`) to `messages`. |
| `tools` | `tool_node()` | Runs each pending `tool_call` in the last `AIMessage` via `TOOL_REGISTRY` and appends one `ToolMessage` per call (including clean errors for unknown tools or bad arguments). |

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

**Not yet available** (planned in IMPLEMENTATION Task 4; see "How the shape evolves"
below): `search_manual`, `extract_specs`, `get_page_text`.

## State — `AgentState`

| Field | Type | Merger | Purpose |
|-------|------|--------|---------|
| `messages` | `list[BaseMessage]` | `add_messages` | The conversation; node outputs are merged in. |
| `model` | `str` | plain assignment | Per-request model override (DECISIONS M3). |

## How the shape evolves (from `graph.py` roadmap)

- **System prompt** — add a `system` message at the head of `messages` before the
  first `chat` call. No new node.
- **RAG tools** — `search_manual`, `extract_specs`, `get_page_text` land in the same
  `TOOL_SCHEMAS` / `TOOL_REGISTRY` in `backend/tools.py`. No graph change.
- **Memory** — add a `summary` field plus a compaction node, and a checkpointer
  (`InMemorySaver` now, `RedisSaver` later). This is the change that grows the graph.

## Keeping this page current

1. Open `backend/agent/graph.py` and read `build_graph()`.
2. Compare the `Diagram`, `Nodes`, `Edges`, and `State` sections above.
3. Update this page in the same commit/PR as any graph change.

> **Branch note.** The `chat -> tools -> chat` loop currently lives on the
> `feat/langgraph-tool-loop` branch and reaches `main` on merge.
