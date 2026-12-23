# Tracing implementation for LangChain/LangGraph agents (mini self-hosted toolkit)

Research date: 2026-12-23. "Local test" means I ran it that day on the target machine (Windows 11, Python 3.14.0, uv 0.12.18; Node 24.14.1 and Docker 28.3.2 are installed but were not exercised) in a throwaway venv, with fake chat models and no real provider. Source-code claims were read from the published wheel or repo at the stated version.

**Recommendation in one paragraph.** Write a thin native SDK: a `BaseCallbackHandler` plus a `@trace` decorator that share one span model, sent from a bounded background queue as JSON to FastAPI. Store in SQLite (WAL, one writer), stream updates to Next.js with FastAPI's built-in SSE. Name columns and attributes after OTel GenAI v0.1.0, but keep the names in one mapping file because everything there is still "Development". Add an OTLP/HTTP protobuf endpoint as a second step: it is about 30 lines and lets existing instrumentors feed the same store.

## 1. OpenTelemetry GenAI semantic conventions: status, names, and OpenInference

### Takeaway
Nothing GenAI-specific is stable. The conventions moved to their own repo, whose first release (v0.1.0, 2026-11-21) contains many breaking renames, and more breaking changes are already queued on main. Use the names, pin the version, and accept old aliases on ingest.

### Cited Findings

**Status and versions**
- GenAI conventions now live in a separate repo. v0.1.0 (2026-11-21) is its first standalone release; it lists changes since semantic-conventions v1.41.0 and depends on v1.45.0 — [v0.1.0 release](https://github.com/open-telemetry/semantic-conventions-genai/releases/tag/v0.1.0)
- The core semconv repo is at v1.46.0 (2026-12-14) — [releases](https://github.com/open-telemetry/semantic-conventions/releases)
- In the GenAI repo's `model/` directory (main, 2026-12-22) every explicit stability marker is `development` (287 of them, zero `stable`). Only borrowed attributes such as `error.type`, `server.address`, `server.port` and `rpc.status_code` are shown as Stable — [repo](https://github.com/open-telemetry/semantic-conventions-genai)

**Breaking renames in v0.1.0 that older tutorials get wrong** — all from the [v0.1.0 release notes](https://github.com/open-telemetry/semantic-conventions-genai/releases/tag/v0.1.0)

| Old | v0.1.0 |
|---|---|
| `gen_ai.workflow.name` | `gen_ai.agent.name` (the workflow span is merged into the internal invoke_agent span; operation stays `invoke_workflow`) |
| `gen_ai.usage.cache_creation.input_tokens` | `gen_ai.usage.cache_write.input_tokens` |
| metric `gen_ai.client.token.usage` | `gen_ai.client.inference.operation.input_tokens` and `.output_tokens` |
| metric `gen_ai.client.operation.duration` | per-operation metrics, e.g. `gen_ai.client.inference.duration`, `gen_ai.execute_tool.duration` |
| provider value `mistral_ai` | `mistral` |
| `rpc.response.status_code` (MCP) | `rpc.status_code` |
| message content as a JSON string on spans | structured values required; the JSON-string fallback was removed |
| `gen_ai.output.messages[].finish_reason` | deprecated; use `gen_ai.response.finish_reasons` |

- Cache token attributes were also removed from the internal `invoke_agent` span; read them from the inference spans — [v0.1.0 release notes](https://github.com/open-telemetry/semantic-conventions-genai/releases/tag/v0.1.0)
- Already merged on main but not in v0.1.0: `gen_ai.tool.call.result` becomes an object with `value` and `parts`; most model request parameters leave the internal agent span; inference span kind may no longer be `INTERNAL`; a new `gen_ai.response.cached`; `interrupted` as a finish reason when the caller closes a stream early — [changelog.d](https://github.com/open-telemetry/semantic-conventions-genai/tree/main/changelog.d)

**Spans in v0.1.0**

| Span | Name format | Kind | Core attributes |
|---|---|---|---|
| Agent / workflow (in-process) | `{gen_ai.operation.name} {gen_ai.agent.name}` | INTERNAL | `gen_ai.operation.name` = `invoke_agent` or `invoke_workflow`; `gen_ai.agent.name`, `gen_ai.agent.description`, `gen_ai.conversation.id`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `error.type` |
| LLM | `{gen_ai.operation.name} {gen_ai.request.model}` | CLIENT | below |
| Tool | `execute_tool {gen_ai.tool.name}` | INTERNAL | `gen_ai.operation.name` = `execute_tool`, `gen_ai.tool.name`, `gen_ai.tool.call.id`, `gen_ai.tool.type`, `gen_ai.tool.description`, `gen_ai.agent.name`, `gen_ai.conversation.id`; opt-in `gen_ai.tool.call.arguments`, `gen_ai.tool.call.result` |
| MCP | `{mcp.method.name} {target}` | CLIENT or SERVER | below |

Sources: [agent spans](https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/gen-ai-agent-spans.md), [client inference](https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/client-inference.md), [execute tool](https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/execute-tool.md), [MCP](https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/mcp.md)

**LLM span attributes** — [client inference v0.1.0](https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/client-inference.md)
- Required: `gen_ai.operation.name`, `gen_ai.provider.name`.
- Request: `gen_ai.request.model`, `.temperature`, `.top_p`, `.top_k`, `.max_tokens`, `.stop_sequences`, `.seed`, `.frequency_penalty`, `.presence_penalty`, `.choice.count`, `.stream`, `.reasoning.level`.
- Response: `gen_ai.response.model`, `gen_ai.response.id`, `gen_ai.response.finish_reasons`, `gen_ai.response.time_to_first_chunk`; also `gen_ai.conversation.id`, `gen_ai.output.type`.
- Usage: `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `gen_ai.usage.cache_read.input_tokens`, `gen_ai.usage.cache_write.input_tokens`, `gen_ai.usage.reasoning.output_tokens`, plus audio/image/text variants.
- Operation values: `chat`, `text_completion`, `generate_content`, `embeddings`, `retrieval`, `execute_tool`, `invoke_agent`, `invoke_workflow`, `create_agent`, `plan`, memory operations and others.
- Provider values include `openai`, `anthropic`, `aws.bedrock`, `azure.ai.openai`, `gcp.gemini`, `gcp.vertex_ai`, `groq`, `ollama`, `deepseek`, `mistral`, `x_ai`.
- Cache read and cache write counts SHOULD be included in `gen_ai.usage.input_tokens` (relevant to cost, section 6) — [inference span, main](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/registry/spans/gen_ai.client.inference.md)

**Content capture**
- Instrumentations SHOULD NOT capture instructions, inputs or outputs by default but SHOULD offer an opt-in. Attributes: `gen_ai.system_instructions`, `gen_ai.input.messages`, `gen_ai.output.messages`; each has a `_ref` twin holding a URI to external storage. Truncating individual message contents while preserving JSON structure is explicitly allowed — [spans doc](https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/gen-ai-spans.md)
- Message shape: `[{"role":"user","parts":[{"type":"text","content":"..."}]}]` — [LLM call examples](https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/non-normative/examples-llm-calls.md)
- The Python helper reads `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT` with values `NO_CONTENT` (default), `SPAN_ONLY`, `EVENT_ONLY`, `SPAN_AND_EVENT` (source, 1.4b0, 2026-12-16) — [opentelemetry-util-genai](https://pypi.org/project/opentelemetry-util-genai/)

**Evaluation**
- Evaluation is an event, `gen_ai.evaluation.result`. Required: `gen_ai.evaluation.name`. Conditional: `gen_ai.evaluation.score.value` (double), `gen_ai.evaluation.score.label`, `error.type`. Recommended: `gen_ai.evaluation.explanation`, `gen_ai.response.id`. It should be parented to the span being evaluated — [events doc](https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/gen-ai-events.md)

**MCP** — [MCP doc](https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/mcp.md)
- Required `mcp.method.name`; then `gen_ai.tool.name`, `gen_ai.prompt.name`, `mcp.resource.uri`, `mcp.session.id`, `mcp.protocol.version`, `jsonrpc.request.id`, `rpc.status_code`, `network.transport` (`pipe` for stdio), and `gen_ai.operation.name` = `execute_tool` for tool calls.
- Trace context is carried inside the JSON-RPC message, in `params._meta.traceparent` (unprefixed, per SEP-414), not only in HTTP headers.

**OpenInference comparison** (openinference-semantic-conventions 0.1.48, 2026-12-03; names read from the package) — [PyPI](https://pypi.org/project/openinference-semantic-conventions/), [repo](https://github.com/Arize-ai/openinference)

| Concept | OTel GenAI | OpenInference |
|---|---|---|
| Span type | `gen_ai.operation.name` | `openinference.span.kind`: LLM, CHAIN, TOOL, RETRIEVER, RERANKER, EMBEDDING, AGENT, GUARDRAIL, EVALUATOR, PROMPT, DECISION, UNKNOWN |
| Model / provider | `gen_ai.request.model`, `gen_ai.provider.name` | `llm.model_name`, `llm.provider`, `llm.system` |
| Tokens | `gen_ai.usage.*` | `llm.token_count.prompt`, `.completion`, `.total`, `.prompt_details.cache_read`, `.prompt_details.cache_write`, `.completion_details.reasoning` |
| Cost | no cost attribute among the span attributes listed above | `llm.cost.prompt`, `.completion`, `.total` |
| Generic I/O | `gen_ai.input.messages`, `gen_ai.output.messages` | `input.value`, `input.mime_type`, `output.value`, `output.mime_type` on any span; `llm.input_messages`, `llm.output_messages` |
| Session | `gen_ai.conversation.id` | `session.id`, `user.id` |
| Graph | none seen in the agent span | `graph.node.id`, `graph.node.parent_id` |

### Inferences
- For the database, use a small internal `kind` enum closer to OpenInference (`agent, chain, llm, tool, retriever, guardrail, mcp, custom`), because plain LangGraph nodes have no natural OTel operation. Export OTel names for agent, LLM, tool and MCP spans.
- `GUARDRAIL` is a useful precedent for the security half of the toolkit; I saw no equivalent in the OTel operation list.
- Ingest aliases worth accepting: `cache_creation` to `cache_write`, `gen_ai.workflow.name` to `gen_ai.agent.name`, and content as either JSON string or structured value. Deployed instrumentors lag the spec.
- A local dev tool can reasonably capture content by default, which departs from OTel guidance. Document it and give one switch to turn it off.

### Gaps
- No published date for GenAI stability was found.
- I did not check which third-party instrumentors already emit v0.1.0 names.

## 2. LangChain callbacks and LangGraph specifics

### Takeaway
One synchronous handler with `run_inline = True`, keyed on `run_id`, captures everything needed. Subclass LangGraph's `GraphCallbackHandler` to get explicit interrupt and resume events, treat `GraphBubbleUp` errors as "interrupted" and not failures, and group traces by `thread_id`.

### Cited Findings

**Versions**

| Package | Current (date) | Milestones |
|---|---|---|
| [langchain](https://pypi.org/project/langchain/) | 1.7.1 (2026-12-21) | 1.0.0 on 2025-10-17; 1.7.0 on 2026-12-15 |
| [langgraph](https://pypi.org/project/langgraph/) | 1.3.6 (2026-12-22) | 1.0.0 on 2025-10-17; 1.1.0 on 2026-03-10; 1.2.0 on 2026-05-12; 1.3.0 on 2026-12-08 |
| [langchain-core](https://pypi.org/project/langchain-core/) | 1.9.6 (2026-12-21) | 1.0.0 on 2025-10-17; 1.9.0 on 2026-12-03 |
| [langgraph-checkpoint](https://pypi.org/project/langgraph-checkpoint/) | 4.4.2 (2026-12-22) | |

All need Python >= 3.11 and installed and ran on Python 3.14.0 (local test).

**What changed in v1**
- `langchain.agents.create_agent` replaces `langgraph.prebuilt.create_react_agent`; middleware is the main extension point; messages gain provider-neutral `content_blocks`; legacy chains, retrievers and hub moved to `langchain-classic` — [LangChain v1 release notes](https://docs.langchain.com/oss/python/releases/langchain-v1)
- Middleware hooks: `before_agent`, `before_model`, `after_model`, `after_agent` (node style) and `wrap_model_call`, `wrap_tool_call` (wrap style). `before_*` runs first to last, `after_*` last to first, and the first middleware is the outermost wrapper. Hooks can return `jump_to` (`end`, `tools`, `model`) if declared with `can_jump_to` — [custom middleware](https://docs.langchain.com/oss/python/langchain/middleware/custom)

**Handler surface** (source, langchain-core 1.9.6) — [callbacks/base.py](https://github.com/langchain-ai/langchain/blob/master/libs/core/langchain_core/callbacks/base.py)
- Starts: `on_chain_start(serialized, inputs)`, `on_chat_model_start(serialized, messages: list[list[BaseMessage]])`, `on_llm_start(serialized, prompts)`, `on_tool_start(serialized, input_str, inputs=...)`, `on_retriever_start(serialized, query)`. They receive keyword `run_id`, `parent_run_id`, `tags`, `metadata`.
- Ends and errors: `on_chain_end/error`, `on_llm_end/error`, `on_tool_end/error`, `on_retriever_end/error`.
- Others: `on_llm_new_token(token, chunk=...)`, `on_text`, `on_retry`, `on_custom_event`, `on_agent_action/finish`, and the newer `on_stream_event`, which fires only for `stream_events(version="v3")` and its async form. `on_llm_new_token` does not fire there; start, end and error callbacks fire either way.
- `on_chat_model_start` raises `NotImplementedError` by default and falls back to `on_llm_start` with stringified messages. Override it, and declare `serialized` and `messages` explicitly (no `*args`).
- `token` may be a string or a list of content blocks.

**Execution and error behaviour** — [callbacks/manager.py](https://github.com/langchain-ai/langchain/blob/master/libs/core/langchain_core/callbacks/manager.py)
- Exceptions in a handler are logged as warnings and swallowed unless `raise_error = True`. Local test: a handler that always raised did not affect the graph result.
- In async runs, a sync handler without `run_inline` is pushed to a thread-pool executor with a copied context. With `run_inline = True` it is called directly on the event loop, so it must be fast.
- An async handler used from sync code while a loop is running is executed on another thread and the caller blocks on the result. A sync, enqueue-only handler avoids this.

**Observed `create_agent` events** (local test, one tool call). Tree: `demo_agent` (root chain) > `model` (chain) > chat model; `tools` (chain) > tool.
- `run_id` values are UUIDv7.
- `serialized` is `None` for graph and node chains; use the `name` keyword. For chat model and tool starts, `name` was `None`: use `serialized["name"]` for tools and metadata `ls_model_name` for models.
- `name` and `metadata` arrive on start events; they are absent on end events apart from `name` in some cases. Keep per-run state from the start.
- `tool_call_id` is passed to `on_tool_start` (also in metadata as `lc_tool_call_id`), and `inputs` holds the structured arguments.
- Tool callbacks ran on worker threads even when others ran on the main thread, so shared handler state needs a lock.
- Metadata seen on node, model and tool runs: `langgraph_step`, `langgraph_node`, `langgraph_triggers`, `langgraph_path`, `langgraph_checkpoint_ns`, `thread_id`, `lc_agent_name`, `ls_integration` (`langchain_create_agent` on the agent, `langchain_chat_model` on the model). Model runs add `ls_provider`, `ls_model_type`, `lc_versions`. The root run has no `langgraph_*` keys.
- `thread_id` from `configurable` was copied into metadata but `user_id` was not. Users must pass `config={"metadata": {"user_id": ...}}`.

**Model identity and token usage**
- `ls_provider`, `ls_model_name`, `ls_temperature` and similar are filled by the chat model class; the default provider is derived from the class name — [chat_models.py](https://github.com/langchain-ai/langchain/blob/master/libs/core/langchain_core/language_models/chat_models.py)
- Read usage from `response.generations[0][0].message.usage_metadata`: `input_tokens`, `output_tokens`, `total_tokens`, `input_token_details{audio, cache_creation, cache_read}`, `output_token_details{audio, reasoning}`. `input_tokens` is the sum of all input types, so cached tokens are included. Extra provider keys may appear — [messages/ai.py](https://github.com/langchain-ai/langchain/blob/master/libs/core/langchain_core/messages/ai.py)
- The resolved model name is in `message.response_metadata["model_name"]`, as LangChain's own usage handler reads it — [callbacks/usage.py](https://github.com/langchain-ai/langchain/blob/master/libs/core/langchain_core/callbacks/usage.py)
- `langchain-openai` (1.8.11) includes usage in streams by default, except when `openai_api_base` or a custom client is set. For OpenAI-compatible local servers, pass `stream_usage=True` or tokens will be missing — [langchain-openai base.py](https://github.com/langchain-ai/langchain/blob/master/libs/partners/openai/langchain_openai/chat_models/base.py)

**Interrupts, resume, checkpoints**
- `langgraph.callbacks.GraphCallbackHandler` adds `on_interrupt(event)` and `on_resume(event)`, with `run_id`, `status`, `checkpoint_id`, `checkpoint_ns` and (for interrupts) `interrupts`. Only subclasses of it receive these events, and the docstring says to pass instances through `config["callbacks"]` — [langgraph/callbacks.py](https://github.com/langchain-ai/langgraph/blob/main/libs/langgraph/langgraph/callbacks.py)
- Local test: with the handler installed only through `register_configure_hook`, neither event was delivered; with the same handler in `config["callbacks"]`, both were. The interrupt event's `checkpoint_id` matched the later resume event's, which gives an exact link between the two traces.
- Local test: an `interrupt()` inside a tool produced `on_tool_error` and then `on_chain_error` on the `tools` node with `GraphInterrupt`, while the root ended normally through `on_chain_end` with `__interrupt__` in the output. Resuming created a new root `run_id`, hence a separate trace, with the same `thread_id`; the tool ran again.
- Langfuse treats `GraphBubbleUp` subclasses as control flow and does not mark them as errors (source, 5.3.0) — [CallbackHandler.py](https://github.com/langfuse/langfuse-python/blob/main/langfuse/langchain/CallbackHandler.py)
- On resume the node restarts from its beginning, so code before the interrupt runs again; the same `thread_id` must be reused — [interrupts docs](https://docs.langchain.com/oss/python/langgraph/interrupts)

**Subgraphs** (local test)
- They nest naturally by `parent_run_id`: `outer` > `sub` (node) > `subg` (graph) > `leaf`. `langgraph_checkpoint_ns` uses `|` between levels, e.g. `sub:<uuid>|leaf:<uuid>`.

**Auto-instrumentation: two known mechanisms**
- `register_configure_hook(context_var, inheritable, handle_class=None, env_var=None)`: any handler held in the ContextVar is attached to every callback manager. `handle_class` is required if `env_var` is given — [tracers/context.py](https://github.com/langchain-ai/langchain/blob/master/libs/core/langchain_core/tracers/context.py)
- OpenInference instead wraps `BaseCallbackManager.__init__` and adds its tracer as an inheritable handler — [instrumentor source](https://github.com/Arize-ai/openinference/tree/main/python/instrumentation/openinference-instrumentation-langchain)

### Inferences
- Use `ContextVar("...", default=handler)` with the configure hook. A default value is visible in every thread and context, while `.set()` in the main thread is not seen by raw new threads. My prototype used the default form successfully in sync and async runs.
- Because the hook did not deliver interrupt events, detect interrupts from `GraphBubbleUp` in `on_*_error` and from `__interrupt__` in the root output. Use `on_interrupt`/`on_resume` as an extra when the handler is passed explicitly.
- Status enum: `running, ok, error, interrupted`. A `threads` view grouping traces by `thread_id` makes pause and resume readable.
- Classify the root as `agent` when `lc_agent_name` is present; label runs with `langgraph_node == name` as nodes, and hide `chain` wrappers by default in the UI.
- For security controls, use middleware (`wrap_tool_call` can block or modify a call). Callbacks are observers and swallow exceptions by default, so they are not an enforcement point.

### Gaps
- Not tested with a real provider: exact `usage_metadata` extras, streaming token flow, cache keys per TTL.
- I did not review the LangGraph 1.1 to 1.3 changelogs in detail; some behaviour above may differ on older 1.x versions.

## 3. Known pitfalls

### Takeaway
Three things matter most: resolve parents from both your own ContextVar and LangChain's run config, never do I/O in the callback, and flush on exit with a time limit.

### Cited Findings

**Context propagation** (local tests)
- Setting a ContextVar inside a non-inline sync handler did not reach the async node body; with `run_inline = True` it did. In sync code the value set by the handler leaked out after the run finished.
- LangChain's `var_child_runnable_config` held the correct current parent (`config["callbacks"].parent_run_id`) in sync nodes, async nodes and `asyncio.to_thread`. In a raw `ThreadPoolExecutor` it was `None`; with `langchain_core.runnables.config.ContextThreadPoolExecutor` it was correct.
- A decorated function that calls a LangChain runnable will have that runnable report the enclosing LangChain run as `parent_run_id`, skipping the decorated span. This rule fixed it, giving correct A > B > C > {D, E} nesting in both sync and async prototypes:

```python
CUR = ContextVar("cur", default=None)      # (span, lc_parent_run_id when entered)

def lc_parent():                            # current LangChain run, if any
    cb = (var_child_runnable_config.get() or {}).get("callbacks")
    return getattr(cb, "parent_run_id", None)

def resolve_parent(lc_id):                  # handler passes parent_run_id; decorator passes lc_parent()
    cur, parent = CUR.get(), runs.get(lc_id)
    if cur and (parent is None or cur[1] == lc_id):
        parent = cur[0]                     # decorated span is the innermost
    return parent
```

  Only the decorator sets `CUR`, and it always resets it in `finally`. The handler only reads it.

**Batching, backpressure, flushing: OTel's BatchSpanProcessor as a model** (source, SDK 1.46.2) — [opentelemetry-python SDK](https://github.com/open-telemetry/opentelemetry-python/tree/main/opentelemetry-sdk)
- Bounded `deque`, daemon worker thread, export on batch size or timer (default delay 5000 ms). When full it logs a warning and drops the oldest item; it never blocks the caller.
- Export exceptions are caught and logged. It suppresses instrumentation during export, so the exporter's own HTTP calls are not traced.
- It reinitialises after `fork`, and `shutdown()` joins the worker with a 30 s default timeout. `force_flush` currently ignores its timeout argument (noted as a TODO in the source).

**Content and truncation**
- Truncate individual contents and keep the JSON valid, as OTel permits — [spans doc](https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/gen-ai-spans.md)

### Inferences
- SDK rules for the mini project:
  1. The callback builds a dict and calls `put_nowait`; wrap the body in `try/except Exception` and log once.
  2. Serialise early with `default=repr`, because LangGraph state is mutable. Cap each string (say 16 KB) and each span (say 256 KB), recording `truncated: true` and the original size.
  3. Send a span at start and again at end, and upsert by ID on the server. Crashed runs then still show, and live view works. This differs from OTel, which exports ended spans only.
  4. Flush every 1 s or 100 items; 2 to 3 s HTTP timeout; retry only 429/502/503/504 with a small cap; then drop and count drops.
  5. `atexit` calls `flush(timeout=2)`. Also expose `flush()` for notebooks, serverless and tests, since a daemon thread dies with the process and `atexit` does not run on a hard kill.
  6. Do not use `asyncio.create_task` for sending: `asyncio.run` cancels leftover tasks at exit. Use a thread.
  7. Evict entries from `run_id -> span` on end or error, with a maximum size, so abandoned runs do not leak.
  8. Redact before enqueueing, so secrets never leave the process.
- For generators and streams, end the span when the iterator is exhausted or closed, not when the function returns.
- Record time to first token once in `on_llm_new_token`; do not send one event per token.
- Measure duration with `time.perf_counter_ns()` and use wall clock only for the start time.

### Gaps
- Sizes and timeouts above are engineering judgement, not sourced benchmarks.

## 4. Storage, schema, live updates

### Takeaway
SQLite in WAL mode with a single writer is enough by a wide margin. ClickHouse is what large platforms use and is overkill here.

### Cited Findings

| Option | Evidence | Verdict |
|---|---|---|
| SQLite | Phoenix uses it by default — [Phoenix config](https://arize.com/docs/phoenix/self-hosting/configuration). WAL lets readers and the writer proceed concurrently, but there is one writer at a time — [SQLite WAL](https://www.sqlite.org/wal.html) | Use this |
| Postgres | Phoenix's alternative backend — [Phoenix config](https://arize.com/docs/phoenix/self-hosting/configuration) | Upgrade path for multi-user or hosted use |
| DuckDB | One process can read and write; several processes only in read-only mode, otherwise its Quack protocol or DuckLake is needed — [DuckDB concurrency](https://duckdb.org/docs/2.0/connect/concurrency.html). 2.0.1 has Windows wheels usable on Python 3.14 — [PyPI](https://pypi.org/project/duckdb/) | Analytics add-on, not the primary store |
| ClickHouse | Self-hosted Langfuse v4 needs Postgres, Redis/Valkey, ClickHouse and S3/blob storage — [Langfuse self-hosting](https://langfuse.com/self-hosting) | Overkill |

- Local micro-benchmark: 20,000 spans with about 2 KB of attributes each, in batches of 100, inserted in 0.68 s; a count and average over them took 14 ms. This is a single run, not a rigorous test.
- WAL does not work over network filesystems, and `synchronous=NORMAL` can lose the last transactions on power failure — [SQLite WAL](https://www.sqlite.org/wal.html)
- **Compatibility flag:** SQLite 3.7.0 to 3.51.2 has a rare WAL-reset corruption bug when two connections write or checkpoint at the same instant; fixed in 3.51.3, 3.50.7 and 3.44.6 — [SQLite WAL](https://www.sqlite.org/wal.html). The dev machine's Python 3.14.0 bundles SQLite 3.50.4 (local check), which is affected.
- FastAPI has native SSE since 0.135.0: `from fastapi.sse import EventSourceResponse, ServerSentEvent`. It sends a keep-alive ping after 15 s, sets `Cache-Control: no-cache` and `X-Accel-Buffering: no`, and supports resuming with `Last-Event-ID` — [FastAPI SSE](https://fastapi.tiangolo.com/tutorial/server-sent-events/). Current FastAPI is 0.168.4 (2026-12-21) — [PyPI](https://pypi.org/project/fastapi/). The module imports on Python 3.14 (local check), so `sse-starlette` is not needed.
- Frontend versions on npm: Next.js 16.5.3 (needs Node >= 20.9) — [npm](https://www.npmjs.com/package/next); React 19.3.1 — [npm](https://www.npmjs.com/package/react); Recharts 3.11.3 — [npm](https://www.npmjs.com/package/recharts); @xyflow/react 13.1.0 — [npm](https://www.npmjs.com/package/@xyflow/react). Declared engine ranges include Node 24.

### Inferences

Suggested schema (derived from the attributes above):

```sql
PRAGMA journal_mode=WAL;  PRAGMA synchronous=NORMAL;  PRAGMA busy_timeout=5000;  PRAGMA foreign_keys=ON;

CREATE TABLE spans (
  trace_id TEXT NOT NULL,  span_id TEXT NOT NULL,  parent_span_id TEXT,
  name TEXT NOT NULL,
  kind TEXT NOT NULL,                 -- agent|chain|llm|tool|retriever|guardrail|mcp|custom
  status TEXT NOT NULL,               -- running|ok|error|interrupted
  start_ns INTEGER NOT NULL,  end_ns INTEGER,
  thread_id TEXT,  user_id TEXT,  agent_name TEXT,  node TEXT,  step INTEGER,
  provider TEXT,  model TEXT,
  input_tokens INTEGER,  output_tokens INTEGER,
  cache_read_tokens INTEGER,  cache_write_tokens INTEGER,  reasoning_tokens INTEGER,
  cost_usd REAL,                      -- NULL means unknown, never 0
  ttft_ms REAL,  error_type TEXT,  error_message TEXT,
  input TEXT,  output TEXT,           -- JSON, truncated
  attributes TEXT NOT NULL DEFAULT '{}',
  updated_seq INTEGER NOT NULL,       -- monotonic, drives SSE
  PRIMARY KEY (trace_id, span_id)
);
CREATE INDEX spans_root   ON spans(start_ns DESC) WHERE parent_span_id IS NULL;
CREATE INDEX spans_thread ON spans(thread_id, start_ns);
CREATE INDEX spans_seq    ON spans(updated_seq);

CREATE TABLE scores (                 -- mirrors gen_ai.evaluation.result; also fits security findings
  id INTEGER PRIMARY KEY, trace_id TEXT NOT NULL, span_id TEXT,
  name TEXT NOT NULL, value REAL, label TEXT, explanation TEXT, source TEXT, created_ns INTEGER NOT NULL
);
```

- A trace is a root span plus aggregates over its `trace_id`; no separate table is needed at first. Sum tokens and cost from `kind='llm'` rows only: agent spans may repeat totals and would double count.
- IDs: 32-hex trace ID and 16-hex span ID, so OTLP data fits. A LangChain `run_id` UUID is exactly 32 hex, so the root `run_id` works as the trace ID. Span IDs need generating: truncating a UUIDv7 to its first 16 hex keeps mostly timestamp and risks collisions.
- Upserts must tolerate out-of-order arrival: `ON CONFLICT DO UPDATE` with `COALESCE(excluded.x, x)`, and never move from a final status back to `running`. Do not enforce a foreign key to the parent, because children often arrive first.
- Funnel all writes through one connection in one process (one uvicorn worker). This gives good batching and also avoids most of the WAL-bug exposure. Upgrading to a Python build with SQLite 3.51.3+ removes it.
- JavaScript numbers lose precision on nanosecond epochs. Send timestamps to the browser as milliseconds or strings.
- SSE: one endpoint `/api/stream` emitting `{trace_id, span_id, updated_seq}`, with `id` = `updated_seq`; the page refetches the affected trace. Replaying with `WHERE updated_seq > last_event_id` makes reconnects correct. Polling every 2 s is an acceptable first version.
- Let the browser's `EventSource` call FastAPI directly (with CORS limited to the dashboard origin) instead of proxying through Next.js, which removes a possible buffering layer. `EventSource` cannot send custom headers, so use a cookie or bind to localhost.
- Dashboard: trace list, tree plus waterfall, detail panel, thread view. A waterfall is plain divs positioned by start and duration; React Flow is optional for a graph view.

### Gaps
- I did not verify which later Python 3.14 patch bundles SQLite 3.51.3 or newer.
- SSE through a Next.js rewrite was not tested.
- DuckDB's page does not address many small writes; "not the primary store" is a judgement based on its one-process write model and this workload.

## 5. OTLP over HTTP in FastAPI

### Takeaway
Worth adding, but second. A protobuf-only `POST /v1/traces` is small, worked on Python 3.14 against the official exporter, and lets OpenInference-instrumented apps send traces with no custom SDK.

### Cited Findings

**Protocol rules** — [OTLP specification](https://opentelemetry.io/docs/specs/otlp/)
- Default port 4318, path `/v1/traces`. `application/x-protobuf` or `application/json`; the response must use the request's content type. Clients may gzip.
- Success is HTTP 200 with `partial_success` unset. Partial success is also 200, and clients must not retry it.
- Retryable: 408, 429, 502, 503, 504. Bad data gets 400. Error bodies must be a protobuf `Status`. Recommended request limit 64 MiB, else 413.
- JSON differs from standard protobuf JSON: trace and span IDs are hex, not base64; enums are integers; 64-bit integers are decimal strings; unknown fields must be ignored.

**Local tests**
- The receiver below accepted the official exporter (opentelemetry-exporter-otlp-proto-http 1.46.2) with gzip, and recorded nested structured `gen_ai.input.messages` correctly.
- `openinference-instrumentation-langchain` 0.1.94 worked with langchain 1.7.1 on Python 3.14 through the same endpoint: correct parent links, `openinference.span.kind`, `session.id` filled from `thread_id`, and LangGraph fields inside a JSON `metadata` attribute. Its package range is Python `>=3.10,<3.15` — [PyPI](https://pypi.org/project/openinference-instrumentation-langchain/)
- Protobuf's `ParseDict` on OTLP JSON does not raise an error; it silently corrupts IDs by reading hex as base64. `5b8efff7...c60c` became a 24-byte value.

```python
from opentelemetry.proto.collector.trace.v1.trace_service_pb2 import (
    ExportTraceServiceRequest, ExportTraceServiceResponse)

def val(v):                                   # AnyValue -> Python
    k = v.WhichOneof("value")
    if k is None: return None
    if k == "array_value":  return [val(x) for x in v.array_value.values]
    if k == "kvlist_value": return {x.key: val(x.value) for x in v.kvlist_value.values}
    return getattr(v, k)                      # bytes_value still needs base64 before JSON

@app.post("/v1/traces")
async def otlp(r: Request):
    body = await r.body()
    if r.headers.get("content-encoding") == "gzip":
        body = gzip.decompress(body)          # cap the decompressed size in real code
    if r.headers.get("content-type", "").split(";")[0] != "application/x-protobuf":
        return Response(status_code=415)
    msg = ExportTraceServiceRequest.FromString(body)
    for rs in msg.resource_spans:
        for ss in rs.scope_spans:
            for s in ss.spans:
                store(s.trace_id.hex(), s.span_id.hex(), s.parent_span_id.hex() or None,
                      s.name, s.start_time_unix_nano, s.end_time_unix_nano,
                      {a.key: val(a.value) for a in s.attributes})
    return Response(ExportTraceServiceResponse().SerializeToString(),
                    media_type="application/x-protobuf")
```

- Dependency: `opentelemetry-proto` 1.46.2 (2026-12-17), a pure-Python wheel — [PyPI](https://pypi.org/project/opentelemetry-proto/). It uses `protobuf`; 7.37.1 has a Windows abi3 wheel — [PyPI](https://pypi.org/project/protobuf/)
- Client setup: `OTLPSpanExporter("http://127.0.0.1:8000/v1/traces")`. Passing `endpoint` uses the URL as given; the exporter's default is `http://localhost:4318/` plus `v1/traces` (source, 1.46.2) — [opentelemetry-python](https://github.com/open-telemetry/opentelemetry-python/tree/main/exporter/opentelemetry-exporter-otlp-proto-http)

### Inferences
- Skip gRPC (4317) and, at first, JSON. If JSON is needed, walk the dict directly instead of using `ParseDict`.
- Do not build the SDK on the OTel SDK initially. A native SDK gives start events, simpler concepts and fewer dependencies. The cost is no free distributed tracing. The shared ID format keeps both routes compatible.
- Normalise attributes in one function: GenAI first, then OpenInference, then raw attributes.
- OTLP sends finished spans only, so live view for OTLP sources shows children before parents. The UI must handle a missing parent.

### Gaps
- OpenInference recorded LangGraph interrupts in my run, but I did not check the resulting span status.
- The endpoint was not tested with JavaScript exporters.

## 6. Model cost calculation

### Takeaway
Cost = each token bucket times its own price. The usual mistake is charging cached tokens twice, because LangChain and OTel both include them in the input total.

### Cited Findings
- LiteLLM's price map is one public JSON file: 6.5 MB and 7,697 entries on 2026-12-23. Keys include `input_cost_per_token`, `output_cost_per_token`, `cache_read_input_token_cost`, `cache_creation_input_token_cost`, `cache_creation_input_token_cost_above_1hr`, `output_cost_per_reasoning_token`, long-context variants such as `input_cost_per_token_above_272k_tokens`, and `_batches`, `_flex`, `_priority` variants — [model_prices_and_context_window.json](https://github.com/BerriAI/litellm/blob/main/model_prices_and_context_window.json)
- Only 2,567 entries have a cache-read price and 1,005 a cache-write price, so fallbacks are needed (counted from the same file) — [price map](https://github.com/BerriAI/litellm/blob/main/model_prices_and_context_window.json)
- Example, USD per million tokens, `claude-haiku-4-5`: input 1.00, output 5.00, cache read 0.10, cache write 1.25 (2.00 for the 1-hour cache) — [price map](https://github.com/BerriAI/litellm/blob/main/model_prices_and_context_window.json)
- Content outside LiteLLM's `enterprise/` directory is MIT licensed — [LICENSE](https://github.com/BerriAI/litellm/blob/main/LICENSE)
- Langfuse puts every token in exactly one bucket and subtracts cache reads and writes from `input` for OTel `gen_ai.usage.*` data; overlapping buckets overstate cost. It prefers a cost sent by the client, infers otherwise, computes at ingestion so later price changes do not alter history, and leaves unmatched models without a cost — [Langfuse cost tracking](https://langfuse.com/docs/observability/features/token-and-cost-tracking)
- `genai-prices` is an alternative Python package (0.4.1, 2026-12-22, Python >= 3.11); I did not evaluate it — [PyPI](https://pypi.org/project/genai-prices/)

### Inferences

```python
def cost(u, p):
    if "input_cost_per_token" not in p or "output_cost_per_token" not in p:
        return None                                   # unknown, not free
    pin, pout = p["input_cost_per_token"], p["output_cost_per_token"]
    read, write = u.cache_read or 0, u.cache_write or 0
    fresh = max(u.input_tokens - read - write, 0)     # total input INCLUDES both
    return (fresh * pin
            + read  * p.get("cache_read_input_token_cost", pin)
            + write * p.get("cache_creation_input_token_cost", pin)
            + u.output_tokens * pout)                 # reasoning tokens are already in output
```

- Worked check with haiku prices: 10,000 input of which 8,000 cache read, 500 output. Correct: 0.0020 + 0.0008 + 0.0025 = $0.0053. Forgetting to subtract gives $0.0133, 2.5 times too high.
- Vendor a trimmed copy (chat models, about 6 price keys) with its download date and a refresh script. Do not fetch 6.5 MB at startup or depend on the network.
- Model lookup order: exact response model, request model, `provider/model`, then the name with its date suffix removed. Allow user overrides. Store the price version used.
- Compute on the server at ingest, so OTLP sources are covered too. Label the figure "estimated".
- Ignored in v1: long-context tiers, 1-hour cache writes, batch/flex/priority pricing, audio, tool fees.

### Gaps
- The price map is community maintained; I did not compare its entries with provider price pages.
- Which extra keys LangChain provider packages emit for cache TTLs was not verified.

## 7. Compatibility summary (Windows 11, Python 3.14, uv, Node 24, Docker)

### Takeaway
No blockers found. The one real flag is the bundled SQLite version.

### Cited Findings
- Installed and imported or run together on Python 3.14.0 (local test): langchain 1.7.1, langgraph 1.3.6, langchain-core 1.9.6, langgraph-checkpoint-sqlite 3.2.0, fastapi 0.168.4, uvicorn, pydantic 2.14.4, protobuf 7.37.1, the OpenTelemetry 1.46.2 packages, openinference-instrumentation-langchain 0.1.94, duckdb 2.0.1.
- `orjson` 3.13.0 ships a cp314 Windows wheel — [PyPI](https://pypi.org/project/orjson/)
- Bundled SQLite is 3.50.4, inside the WAL-reset bug range — [SQLite WAL](https://www.sqlite.org/wal.html)
- SQLite in WAL mode requires all processes on the same host and does not work over a network filesystem — [SQLite WAL](https://www.sqlite.org/wal.html)

### Inferences
- In Docker on Windows, keep the database in a named volume, not a bind-mounted Windows folder, since bind mounts cross a host/VM file-sharing layer. For development, run FastAPI and Next.js directly and skip Docker.
- Publish ports as `127.0.0.1:8000:8000`; traces contain prompts and tool data.
- Windows has no `fork`, so fork handling can wait, but Linux users running gunicorn with preload will need the worker thread started lazily per process.
- On Windows, `localhost` may resolve to IPv6 first; use `127.0.0.1` in SDK defaults.

### Gaps
- No Docker image, Next.js build or real-provider run was tested.
