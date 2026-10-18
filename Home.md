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
| `search_manual` | `query: string`, `vehicle_id: string`, `manual_id: string?`, `top_k: integer?` | Stub. Returns sample text chunks with page numbers, and copies the `vehicle_id` and `manual_id` from the call. |
| `extract_specs` | `subject: string`, `vehicle_id: string`, `manual_id: string?` | Stub. Returns sample key and value specs with units and page numbers. |
| `get_page_text` | `page_numbers: integer[]`, `manual_id: string`, `vehicle_id: string?` | Stub. Returns the full text of the requested pages for the given manual. |

A stub is a temporary body that returns sample data. The three RAG tools are
stubs, so the graph loop runs end to end before real retrieval is in place. The
stubs answer for any vehicle, and no manual is built into them. IMPLEMENTATION
Task 4 replaces the bodies, not the contracts (see "How the shape evolves"
below).

## State — `AgentState`

| Field | Type | Merger | Purpose |
|-------|------|--------|---------|
| `messages` | `list[BaseMessage]` | `add_messages` | The conversation; node outputs are merged in. |
| `model` | `str` | plain assignment | Per-request model override (DECISIONS M3). |
| `vehicle_id` | `str \| None` | plain assignment | Scopes the conversation to one vehicle (SPECIFICATION §6). Retrieval reads it when real Qdrant search lands (Task 4). |

## How the shape evolves (from `graph.py` roadmap)

- **System prompt** — add a `system` message at the head of `messages` before the
  first `chat` call. No new node.
- **RAG tools** — `search_manual`, `extract_specs`, and `get_page_text` are
  registered in `TOOL_SCHEMAS` and `TOOL_REGISTRY` in `backend/tools.py`. Real
  retrieval replaces the executor bodies only. No graph change.
- **Memory** — add a `summary` field plus a compaction node, and a checkpointer
  (`InMemorySaver` now, `RedisSaver` later). This is the change that grows the graph.

## Keeping this page current

1. Open `backend/agent/graph.py` and read `build_graph()`.
2. Compare the `Diagram`, `Nodes`, `Edges`, and `State` sections above.
3. Update this page in the same commit/PR as any graph change.
