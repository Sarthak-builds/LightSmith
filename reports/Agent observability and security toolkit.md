# Trace the attack path, not everything

LightSmith should be a small, local-first tracer that explains the *security story* of a LangGraph run: which tool result brought in untrusted content, what private data the agent then touched, and which outbound call completed the path. Do not pitch it as "LangSmith with guardrails". Langfuse shipped gateway guardrails on 27 November 2026 and an MCP tool gateway on 21 December ([changelog](https://langfuse.com/llms-changelog.txt)), and LangSmith has beta tool policies that forbid or require approval ([LangSmith](https://docs.langchain.com/langsmith/tool-gateway-policies.md)). What a text search of both vendors' docs did not turn up is flow detection from untrusted input to outbound call, tool-definition drift checks, or least-privilege audits. The recommended build is a native callback-based Python SDK, FastAPI with SQLite, a compact trace UI, four narrow binary LLM judges, and a deterministic policy hook on LangChain's `wrap_tool_call`. Classifiers stay advisory, because adaptive attackers bypassed 12 recent defenses, most with success above 90% ([Nasr et al.](https://arxiv.org/abs/2510.09023)). The strongest portfolio evidence will be measured results: a published calibration report for at least one judge, and the share of benign AgentDojo tasks the policy interrupts. The competitive gap is real but young, and could narrow within a quarter.

*Evidence labels: "local test" means a small check run on the target machine (Windows 11, Python 3.14.0) on 23 December 2026, with fake models. "Our default" means engineering judgement, not a sourced benchmark.*

## Guardrails became commodity; flow analysis did not

### What the incumbents already cover

Nested traces, sessions, cost, scores, datasets, experiments, LLM judges and prompt versioning are table stakes. The leaders have moved on to gateways, trace clustering and assistants that read traces and open pull requests, such as LangSmith Engine ([docs](https://docs.langchain.com/langsmith/engine)). A solo project loses that race, so it should build only enough platform to make its security analysis usable.

The incumbents' security features are real but shallow in specific ways. Langfuse's built-in injection check matches known phrases and defaults to logging ([Langfuse](https://langfuse.com/docs/gateway/features/guardrails)). Its MCP Gateway filters on `<server>:<tool>` name patterns, with no argument conditions or approval step described ([Langfuse](https://langfuse.com/docs/gateway/features/mcp-gateway)). LangSmith's Tool Gateway matches on **caller and tool only**, allows unmatched calls, and has callers approve their own requests ([LangSmith](https://docs.langchain.com/langsmith/tool-gateway-policies.md)). Its gateway traces **never record arguments or results** ([LangSmith](https://docs.langchain.com/langsmith/tool-gateway-traces.md)).

| Capability | Langfuse | LangSmith | LightSmith position |
|---|---|---|---|
| Secret/PII redaction | Gateway | Outbound only; PII gated | Include; not a differentiator |
| Injection detection | Heuristic or third party | Evaluator, red-team beta | Show where it entered and what followed |
| Tool allow/deny | Name patterns | Caller + tool | **Argument- and context-aware** |
| Untrusted → private → outbound flow | Not found | Not found | **Lead differentiator** |
| Least-privilege audit (granted vs used) | Not found | Not found | **Cheap differentiator** |
| Tool-definition hash and drift | Not found | Not found | **Cheap differentiator** |
| Attack regression suite | Assemble from datasets | Private beta, Cloud | Open, local, in CI |

"Not found" rests on searching 135 Langfuse and 184 LangSmith documentation pages ([Langfuse index](https://langfuse.com/llms-docs.txt), [LangSmith index](https://docs.langchain.com/llms.txt)). That is good evidence of absence, not proof. The ideas themselves are not new either: Invariant wrote flow rules over traces ([Invariant](https://github.com/invariantlabs-ai/invariant)), and Snyk Agent Scan checks MCP servers for tool poisoning ([Snyk](https://github.com/snyk/agent-scan)). LightSmith's claim is that it joins these checks to the trace.

### What to build and what to refuse

| Build (v1) | Build thin (v1.1) | Skip |
|---|---|---|
| Nested typed spans; token, cost, latency and error rollups | OTLP/HTTP protobuf ingest | General LLM or MCP gateway |
| Trace list, tree plus waterfall, detail panel, thread view | Datasets, experiments, CI gate | Prompt management, playground |
| **Security findings view and flow graph** | Tool-definition drift, least-privilege report | Annotation queues, clustering |
| Policy hook, session-flow check, redaction | Optional ONNX injection classifier | Chat assistant over traces |
| Four judges plus deterministic checks | Webhook on high-severity findings | SSO, RBAC, widget builder |

User complaints are anecdotal but suggest cheap wins: a painful Langfuse v2-to-v3 migration ([HN](https://news.ycombinator.com/item?id=46656836)), a v4 root span showing $0.00 instead of trace cost ([issue 16077](https://github.com/langfuse/langfuse/issues/16077)), and LangSmith self-hosting limited to Enterprise ([pricing](https://www.langchain.com/pricing)). So aim for a one-command start, spans visible within about a second, correct cost rollups, and a landing page that opens on "3 risky runs" and not on a raw table.

Release under MIT or Apache-2.0. Langfuse outside `ee/` is MIT ([licence](https://raw.githubusercontent.com/langfuse/langfuse/main/LICENSE)) and safe to study. Phoenix is Elastic License 2.0 ([licence](https://raw.githubusercontent.com/Arize-ai/phoenix/main/LICENSE)), so do not copy its code or prompts into a permissively licensed repo.

## Native callbacks and SQLite beat a full telemetry stack

### Use OTel names, but isolate them

**Nothing GenAI-specific in OpenTelemetry is stable.** The conventions moved to their own repository, whose first release, v0.1.0 (21 November 2026), renamed many fields ([release notes](https://github.com/open-telemetry/semantic-conventions-genai/releases/tag/v0.1.0)). More breaking changes are already merged, including turning `gen_ai.tool.call.result` into an object ([changelog.d](https://github.com/open-telemetry/semantic-conventions-genai/tree/main/changelog.d)). Pin v0.1.0, keep every name in one mapping file, and accept old aliases on ingest.

| Purpose | v0.1.0 name | Trap |
|---|---|---|
| Operation | `gen_ai.operation.name` (`chat`, `execute_tool`, `invoke_agent`, `retrieval`…) | Plain LangGraph nodes have no natural operation |
| Model | `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.response.model` | Provider is `mistral`, was `mistral_ai` |
| Usage | `gen_ai.usage.input_tokens`, `.output_tokens`, `.cache_read.input_tokens`, `.cache_write.input_tokens`, `.reasoning.output_tokens` | Was `cache_creation`, not `cache_write` |
| Agent, thread | `gen_ai.agent.name`, `gen_ai.conversation.id` | `gen_ai.workflow.name` is gone |
| Tool | `gen_ai.tool.name`, `.call.id`, `.call.arguments`, `.call.result`, `.description` | Arguments and results are opt-in |
| Content | `gen_ai.input.messages`, `gen_ai.output.messages`, `gen_ai.system_instructions` | Must be structured; JSON-string fallback removed |
| Eval result | event `gen_ai.evaluation.result` with `.name`, `.score.value`, `.score.label`, `.explanation` | Parent it to the evaluated span |

Field names come from the [client inference](https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/client-inference.md), [execute tool](https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/execute-tool.md) and [events](https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/gen-ai-events.md) documents. Internally, use a smaller `kind` enum: `agent, chain, llm, tool, retriever, guardrail, mcp, custom`. It borrows from OpenInference, which already defines `GUARDRAIL` ([OpenInference](https://github.com/Arize-ai/openinference)).

OTel says instrumentations should not capture content by default ([spans doc](https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/gen-ai-spans.md)). A local security tool needs content to work, so capture redacted content by default, document the departure, and offer one switch to disable it.

### Capture with one handler; enforce somewhere else

Target **langchain 1.7.1** ([PyPI](https://pypi.org/project/langchain/)), **langgraph 1.3.6** ([PyPI](https://pypi.org/project/langgraph/)) and **langchain-core 1.9.6** ([PyPI](https://pypi.org/project/langchain-core/)), all needing Python 3.11 or later. Write one synchronous handler that subclasses `GraphCallbackHandler`, set `run_inline = True`, key state on `run_id` behind a lock, and only enqueue. Without `run_inline`, async runs push sync handlers to a thread pool with a copied context ([manager.py](https://github.com/langchain-ai/langchain/blob/master/libs/core/langchain_core/callbacks/manager.py)). Handler exceptions are swallowed by default, so **callbacks can observe but cannot enforce**. Enforcement belongs in middleware.

Six details will otherwise cost debugging time. First, override `on_chat_model_start` explicitly, because its default falls back to stringified prompts ([base.py](https://github.com/langchain-ai/langchain/blob/master/libs/core/langchain_core/callbacks/base.py)). Second, read usage from `response.generations[0][0].message.usage_metadata`, whose `input_tokens` **includes cached tokens** ([ai.py](https://github.com/langchain-ai/langchain/blob/master/libs/core/langchain_core/messages/ai.py)). Third, OpenAI-compatible local servers need `stream_usage=True` or token counts go missing ([langchain-openai](https://github.com/langchain-ai/langchain/blob/master/libs/partners/openai/langchain_openai/chat_models/base.py)). Fourth, treat `GraphBubbleUp` subclasses as status `interrupted`, not `error`, as Langfuse does ([source](https://github.com/langfuse/langfuse-python/blob/main/langfuse/langchain/CallbackHandler.py)).

Fifth, interrupt events reach only `GraphCallbackHandler` subclasses, and its docstring says to pass instances through `config["callbacks"]` ([callbacks.py](https://github.com/langchain-ai/langgraph/blob/main/libs/langgraph/langgraph/callbacks.py)). In a local test, a handler installed only through `register_configure_hook` never received them, so also detect `GraphBubbleUp` and `__interrupt__` in the root output. Sixth, a resume restarts the node from its beginning ([interrupts docs](https://docs.langchain.com/oss/python/langgraph/interrupts)). Locally it also created a new root run, hence a separate trace. The UI must therefore group by `thread_id`.

A `@trace` decorator adds one more trap: a LangChain call inside a decorated function reports the enclosing LangChain run as its parent and skips the decorated span. The prototype fixed this by storing `(span, lc_parent_run_id_at_entry)` in a ContextVar. If that stored ID equals the incoming `parent_run_id`, or the incoming parent is unknown, the decorated span is the true parent. Only the decorator sets the variable, and it resets it in `finally`.

### Ship spans from a bounded queue

Copy the shape of OTel's `BatchSpanProcessor`: a bounded queue, a daemon worker, drops instead of blocking, and swallowed export errors ([OTel SDK](https://github.com/open-telemetry/opentelemetry-python/tree/main/opentelemetry-sdk)). Our defaults are a flush every 1 second or 100 spans, a 2-3 second HTTP timeout, capped retries on 429/502/503/504, a visible drop counter, and `atexit` calling `flush(timeout=2)`. Cap strings at 16 KB and spans at 256 KB, keep the JSON valid, and record `truncated` with the original size. Serialise immediately, because LangGraph state is mutable. Redact before enqueueing, on a copy, so the agent still sees the original value.

Send each span at start and again at end. That departs from OTel, which exports only finished spans, but it gives live view and leaves evidence of crashed runs.

### One SQLite process is enough

Langfuse self-hosting needs Postgres, Redis or Valkey, ClickHouse and blob storage ([docs](https://langfuse.com/self-hosting)). LightSmith needs none of them. Phoenix uses SQLite by default ([docs](https://arize.com/docs/phoenix/self-hosting/configuration)), and WAL mode lets readers continue during a write, with one writer at a time ([SQLite](https://www.sqlite.org/wal.html)). Postgres is the upgrade path. DuckDB suits analytics more than a multi-process primary store, since only one process can read and write ([DuckDB](https://duckdb.org/docs/2.0/connect/concurrency.html)).

Borrow one lesson from Langfuse v4: a single wide observations table with trace attributes copied onto every row, because trace-observation joins became slow ([engineering post](https://langfuse.com/blog/2026-03-10-simplify-langfuse-for-scale)). Ignore its immutability rule. Updates hurt in ClickHouse; a start-then-end upsert is routine in a small row store.

```sql
PRAGMA journal_mode=WAL; PRAGMA synchronous=NORMAL; PRAGMA busy_timeout=5000;

CREATE TABLE spans (
  trace_id TEXT NOT NULL, span_id TEXT NOT NULL, parent_span_id TEXT,  -- 32 / 16 hex
  name TEXT NOT NULL, kind TEXT NOT NULL,
  status TEXT NOT NULL,                 -- running|ok|error|interrupted
  start_ns INTEGER NOT NULL, end_ns INTEGER, ttft_ms REAL,
  thread_id TEXT, user_id TEXT, agent_name TEXT, node TEXT, step INTEGER,
  provider TEXT, model TEXT,
  input_tokens INTEGER, output_tokens INTEGER,
  cache_read_tokens INTEGER, cache_write_tokens INTEGER, reasoning_tokens INTEGER,
  cost_usd REAL, price_version TEXT,    -- NULL cost = unknown, never 0
  error_type TEXT, error_message TEXT,
  input TEXT, output TEXT, attributes TEXT NOT NULL DEFAULT '{}',
  updated_seq INTEGER NOT NULL,         -- drives live updates
  PRIMARY KEY (trace_id, span_id));

CREATE TABLE scores (
  id INTEGER PRIMARY KEY, trace_id TEXT NOT NULL, span_id TEXT,
  name TEXT NOT NULL, label TEXT, value REAL, explanation TEXT,
  evaluator_version TEXT, judge_model TEXT, prompt_hash TEXT,
  sample_reason TEXT, cost_usd REAL, error TEXT, created_ns INTEGER NOT NULL);

CREATE TABLE findings (
  id INTEGER PRIMARY KEY, trace_id TEXT NOT NULL, span_id TEXT, thread_id TEXT,
  rule_id TEXT NOT NULL, severity TEXT NOT NULL,
  method TEXT NOT NULL,                 -- deterministic|heuristic
  mode TEXT NOT NULL,                   -- monitor|enforce
  decision TEXT NOT NULL,               -- allow|flag|require_approval|block
  evidence TEXT, taxonomy TEXT, created_ns INTEGER NOT NULL);
```

Index `(start_ns DESC) WHERE parent_span_id IS NULL`, `(thread_id, start_ns)` and `updated_seq`. Upserts must tolerate disorder: use `COALESCE(excluded.x, x)`, never move a final status back to `running`, and do not put a foreign key on the parent. The root `run_id` works as the trace ID, but generate span IDs, because truncating a UUIDv7 leaves mostly timestamp. Sum tokens and cost from `kind='llm'` rows only, or agent spans double count.

**Check the SQLite build.** Versions 3.7.0 to 3.51.2 have a rare WAL corruption bug when two connections write or checkpoint at once; 3.51.3, 3.50.7 and 3.44.6 fix it ([SQLite](https://www.sqlite.org/wal.html)). The dev machine's Python 3.14.0 bundles 3.50.4, which is affected. Run one uvicorn worker, send all writes through one connection, and warn on startup when `sqlite3.sqlite_version` is affected.

### Get cost right and stream updates simply

Cost has one common bug, charging cached tokens twice. The formula is:

`cost = (input − cache_read − cache_write) × p_in + cache_read × p_read + cache_write × p_write + output × p_out`

At `claude-haiku-4-5` prices of $1.00 input, $5.00 output and $0.10 cache read per million tokens ([LiteLLM price map](https://github.com/BerriAI/litellm/blob/main/model_prices_and_context_window.json)), a call with 10,000 input tokens, 8,000 of them cached, and 500 output tokens costs $0.0053. Skipping the subtraction gives $0.0133, 2.5 times too high. Reasoning tokens are already inside output. Vendor a trimmed, dated copy of the price map, compute at ingest, store the price version, and return NULL for unknown models. Label the figure "estimated" and state that v1 ignores long-context tiers, one-hour cache writes and batch pricing.

For live view, FastAPI has had native server-sent events since 0.135.0, including `Last-Event-ID` support ([FastAPI](https://fastapi.tiangolo.com/tutorial/server-sent-events/)). Emit `{trace_id, span_id, updated_seq}` and let the page refetch. Send timestamps to the browser as strings or milliseconds, since JavaScript loses nanosecond precision. Next.js 16.5.3 ([npm](https://www.npmjs.com/package/next)) is a sound frontend choice. Draw the waterfall with plain positioned divs, and reserve `@xyflow/react` 13.1.0 ([npm](https://www.npmjs.com/package/@xyflow/react)) for the security graph.

Add `POST /v1/traces` second. Accept protobuf only, support gzip with a decompressed-size cap, and return 415 for other types. Do not parse OTLP JSON with protobuf's `ParseDict`: the spec encodes IDs as hex, not base64 ([OTLP](https://opentelemetry.io/docs/specs/otlp/)), and a local test showed silent ID corruption. The payoff is compatibility: `openinference-instrumentation-langchain` 0.1.94 ([PyPI](https://pypi.org/project/openinference-instrumentation-langchain/)) sent correct trees to a prototype endpoint of about 30 lines.

## Four calibrated binary judges outweigh forty metrics

### Define the RAG triad yourself

The triad checks three edges: is the context relevant to the question, is the answer grounded in the context, and does the answer address the question ([TruLens](https://www.trulens.org/getting_started/core_concepts/rag_triad/)). None needs a reference answer, so all three run on live traces. Library versions are not interchangeable, though. TruLens scores each sentence 0-3 and averages ([source](https://github.com/truera/trulens/blob/main/src/feedback/trulens/feedback/llm_provider.py)). RAGAS faithfulness divides supported statements by total statements ([source](https://github.com/vibrantlabsai/ragas/blob/main/src/ragas/metrics/collections/faithfulness/metric.py)). RAGAS answer relevancy generates three questions from the answer and averages embedding similarity to the original ([source](https://github.com/vibrantlabsai/ragas/blob/main/src/ragas/metrics/collections/answer_relevancy/metric.py)), which leaves a cosine value with no natural pass mark.

| Judge | Output | Label rule | Unit |
|---|---|---|---|
| `groundedness` | `[{claim, evidence_quote, supported}]` | Fail if any claim is unsupported; also show supported ÷ total | Answer span |
| `context_relevance` | One boolean per chunk, in one call | Pass if any chunk is relevant; also show relevant ÷ retrieved as noise | Retriever span |
| `answer_relevance` | `{reasoning, label}` | Direct pass/fail/unknown | Root span |
| `tool_call_correctness` | `selection_ok`, `arguments_ok` | Two separate labels | Each tool-calling LLM span |

These definitions are our recommendation. For groundedness, verify in code that each `evidence_quote` is a substring of the context, a cheap check on judge fabrication. Label abstentions separately. Store the ordered `contexts[]` with document ID, rank and retriever score, plus **the exact context placed in the prompt** and the standalone rewritten question for multi-turn chats. If redaction or truncation altered the context, judge against the stored version, and return `unknown` when truncation removed evidence. State the triad's limit in the UI: an answer faithful to a wrong document passes all three.

Judge spans, not whole traces. In one 2026 study, GPT-5.4 localised 0.292 of errors on TRAIL/GAIA when shown the whole trace and **0.823 when run per span** with aggregation ([arXiv 2605.14865](https://arxiv.org/html/2605.14865)). The authors work on this commercially, so trust the direction more than the size. Add `task_success` as a fifth judge only if the demo agent has a clear success rule.

Everything else should be free, deterministic code on every trace: JSON-schema validation of arguments, tool-name existence, tool error rate, repeated identical calls, and step, token and latency counts. For trajectory matching, port the four modes of agentevals, `strict`, `unordered`, `subset` and `superset` ([source](https://github.com/langchain-ai/agentevals/blob/main/python/agentevals/trajectory/match.py)). Default to `superset`, which tolerates harmless extra calls.

### Build the judges; do not wrap a library

The logic amounts to a few hundred lines, while the libraries bring weight: `ragas` 0.4.4 ([PyPI](https://pypi.org/project/ragas/)) resolved to 93 packages in our count and `deepeval` 4.3.7 ([PyPI](https://pypi.org/project/deepeval/)) to 82, against 5 for `pydantic` alone. Use `pydantic` and one provider client behind a `Judge` protocol. Offer RAGAS only as an optional adapter, for a "ours versus RAGAS on the same labels" comparison.

Each judge gets one criterion, explicit pass and fail conditions, two to four labelled examples including a borderline failure, and the schema `{reasoning, evidence, label: pass|fail|unknown}`. An "Unknown" exit follows Anthropic's advice ([Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)). Tell the judge to ignore formatting: style bias ranged from +0.10 to +0.76 across five judges in a 2026 test, while position bias stayed at or below 0.04 ([Judging the Judges](https://arxiv.org/html/2604.23178)).

Binary labels are contested. Practitioners prefer them for consistency ([evals FAQ](https://hamel.dev/blog/posts/evals-faq/)), yet a NeurIPS 2026 paper found five-point ratings tracked humans better on holistic qualities, while still endorsing binary for atomic verification ([Ask, Then Grade](https://neurips.cc/virtual/2026/161241)). LightSmith's checks are atomic, so binary fits. Pin the judge model and hash the prompt on every score, because switching models moved leniency by up to 56.1 points ([Design Choices study](https://arxiv.org/html/2610.05094)). Skip juries: a three-model vote reached 80.7% on FaithBench against 84.0% for the best single judge ([FaithJudge](https://arxiv.org/html/2505.04847v2)).

### Calibrate one judge properly

Published guidance asks for 100-200 expert labels per failure mode, split 10-20% train, 40-45% dev and 40-45% test, ideally with 30-50 passes and 30-50 fails in both dev and test ([evals FAQ](https://hamel.dev/blog/posts/evals-faq/)). Four judges at that standard is too much labelling for a mini project. **Calibrate `groundedness` fully and badge the others "uncalibrated".** Freeze the prompt, model and threshold, run the test split once, and publish the confusion matrix, TPR, TNR, kappa, unknown rate and Wilson intervals. Group the split by source document or conversation to prevent leakage. Injected faults, such as a deleted supporting chunk, can enrich the failures if tagged synthetic.

A reasonable bar, our judgement, is **TPR and TNR both at least 0.80** on test, with lower bounds shown. Sample size limits the claim: 45 correct out of 50 gives a 95% Wilson interval of about 0.79 to 0.96, so say "roughly 80% or better", not "90% accurate". Always state prevalence beside kappa. A judge with TPR and TNR of 0.90 scores kappa 0.80 when half the cases fail and 0.43 when 5% do.

Raw flag rates also need correcting ([method](https://arxiv.org/html/2511.21140)). With "failure" as the positive class, `true_rate = (flagged + TNR − 1) / (TPR + TNR − 1)`. If a judge flags 15% with TPR 0.85 and TNR 0.92, the corrected failure rate is 9.1%.

### Sample online, gate offline

Run deterministic checks on every trace, and judges asynchronously on a 5-10% random sample plus errors, repeated calls and traces with security findings. That percentage is our default; no source establishes an optimum. Store `sample_reason` and compute quality rates from the random stratum only. Cache on `hash(judge_model, prompt_version, inputs)`, enforce a daily budget, and report evaluator spend separately from application spend.

In CI, hard-fail on deterministic checks and must-pass regressions. Compare judge results per example against the stored baseline and print the flips, instead of gating on a small move in the mean. A judge error must never count as a pass. Start with 20-50 tasks drawn from real failures, which Anthropic calls a great start ([Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)).

## Deterministic controls block; classifiers only advise

### Why detection cannot carry the promise

Filters fail when attackers adapt. Protect AI, PromptGuard and Model Armor all exceeded 90% attack success in the adaptive study ([arXiv 2510.09023](https://arxiv.org/html/2510.09023)). In AgentDojo's own GPT-4o results, an injection detector cut attack success from 57.69% to 7.95% but dropped benign utility from 69.0% to 41.49%. A simple tool filter reached 6.84% **with utility at 73.13%** ([AgentDojo](https://arxiv.org/html/2406.13352)).

Base rates make this worse: at 1% false positives, 70% recall and one injected output per thousand, only about 6.5% of alerts are real. Deterministic checks fail too, through wrong labels, missing hooks and approval fatigue, but those failures can be listed and tested. The evidence is not airtight: a June 2026 paper says systems such as CaMeL and FIDES were validated only on static benchmarks, and its own small adaptive test supports but does not establish their advantage ([arXiv 2606.26479](https://arxiv.org/abs/2606.26479)).

### The headline feature: session flow checks

Simon Willison's lethal trifecta is private data, untrusted content and external communication in one agent ([Willison](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)). Meta's Rule of Two lets an unsupervised session hold at most two of three similar capabilities, with a broader third leg that includes changing state ([Meta](https://ai.meta.com/blog/practical-ai-agent-security/)). Both can be checked mechanically **if a human labels each tool**.

The algorithm is small. Register every tool with the labels `reads_untrusted`, `reads_private`, `external_sink` and `state_change`; an unlabelled tool is `unknown`, never `safe`. Keep two sticky flags per thread, `tainted` and `holds_private`. When an `external_sink` call arrives with both set, record a finding in monitor mode or require approval in enforce mode. When only `tainted` is set and the tool changes state, apply the same policy, following FIDES's rule that consequential calls proceed only from trusted context ([FIDES](https://arxiv.org/html/2505.23643)).

Report three severities: *capability exposure* (the agent holds tools covering all three legs), *session exposure* (all three were used, with the sink last), and *observed flow* (private output text overlaps the sink's arguments). Overlap is evidence; its absence proves nothing, because paraphrase or encoding defeats it.

Call this "session-level taint flags", not taint tracking. It will over-flag: any assistant that reads mail and then sends mail trips it. Recipient and domain allowlists reduce the noise. We found no published false-positive rate for trifecta-style checks on real traces, so **measuring one on AgentDojo's benign tasks would be a genuine contribution**.

### The enforcement hook

`wrap_tool_call(request, handler)` can skip the handler and return a `ToolMessage`, which blocks the call; the first middleware in the list wraps all others ([LangChain](https://docs.langchain.com/oss/python/langchain/middleware/custom)). This sketch follows the documented signatures and has not been executed.

```python
class PolicyMiddleware(AgentMiddleware):
    def wrap_tool_call(self, request, handler):
        d = self.policy.check(request.tool_call["name"], request.tool_call["args"], request.state)
        self.audit(d)                               # record allows as well as blocks
        if d.action == "block":
            return ToolMessage(content=f"Blocked by policy {d.rule_id}",
                               tool_call_id=request.tool_call["id"], status="error")
        return handler(request)
```

Evaluate rules in this order: deny unknown tools; validate arguments with Pydantic, plus allowlists applied to *parsed* URLs and *resolved* paths, never substrings; check session flags; limit repeats of `(tool, hash(canonical_args))`, by default three; then check token and cost budgets. Reuse LangChain's `ToolCallLimitMiddleware`, `ModelCallLimitMiddleware` and `PIIMiddleware` where they fit. Note that `PIIMiddleware` leaves tool-result scanning off by default and does not check tool-call arguments ([built-ins](https://docs.langchain.com/oss/python/langchain/middleware/built-in)).

Approval should reuse `HumanInTheLoopMiddleware`, which needs a checkpointer and `thread_id`. Its `when` predicate **runs again on resume and must return the same answer**, otherwise the tool runs and the reviewer's decision is ignored ([HITL docs](https://docs.langchain.com/oss/python/langchain/human-in-the-loop)). Keep the flags monotonic and persisted in graph state so the answer cannot flip. Deny with `reject`, because `respond` is recorded as a successful tool result.

Parallel tool calls can race the flags, so evaluate the whole batch in `after_model` or treat siblings as concurrent sources. Fail closed on policy errors and open on telemetry errors. Provide an async wrapper as well; confirm the `awrap_tool_call` name before coding, since this research did not verify it. The README must say that direct SDK calls, provider-hosted tools and code inside a tool bypass the hook.

### Secrets, classifiers and two cheap audits

For secrets, vendor MIT-licensed gitleaks rules ([config](https://github.com/gitleaks/gitleaks/blob/master/config/gitleaks.toml)). In a local test 199 of 222 compiled directly in Python `re`, and gating rules by their `keywords` cut a 10 KB scan from 175 ms to 7 ms. Add entropy thresholds, an allowlist, email matching and checksum-validated card numbers. Avoid TruffleHog's AGPL code ([repo](https://github.com/trufflesecurity/trufflehog)), and leave Presidio as an optional extra.

Several tools that older guides recommend are now traps. LLM Guard is archived ([repo](https://github.com/protectai/llm-guard)) and supports only Python below 3.13; on 3.14 a wheels-only install silently fetched the ancient 0.0.2. Rebuff is archived too ([repo](https://github.com/protectai/rebuff)), and NeMo Guardrails 0.25.0 requires Python below 3.14 ([PyPI](https://pypi.org/project/nemoguardrails/)). ProtectAI's v2 classifier flagged **30.1% of benign AgentDojo outputs** in an independent October 2026 preprint ([arXiv 2610.03448](https://arxiv.org/pdf/2610.03448)).

If time allows one classifier, use `Horizon-Labs/prompt-injection-guard-small`: Apache-2.0, ungated, 268 MB quantised ONNX ([model card](https://huggingface.co/Horizon-Labs/prompt-injection-guard-small)). Locally it showed 0% false positives on 51 benign InjecAgent templates and 3.5% on NotInject's 339 prompts, with a median of 276 ms at 512 tokens on CPU. It is three months old and mostly vendor-evaluated. Pin the revision and `tokenizers<1`, set `intra_op_num_threads`, run it asynchronously on tool results, and never let it block.

Two audits cost almost nothing. Hashing canonical `{name, description, input_schema}` for each tool and diffing between runs exposes a changed tool description, which ATLAS catalogues as AML.T0110.000 ([ATLAS](https://github.com/mitre-atlas/atlas-data/tree/main/dist/v6)). Subtracting tools used from tools registered, over a window of traces, yields a least-privilege report.

### Map findings to current taxonomies, modestly

Always print the edition year, because the OWASP LLM Top 10 was reordered in August 2026: Excessive Agency is now LLM03 and Unbounded Consumption LLM06 ([CSA](https://cloudsecurityalliance.org/blog/2026/10/21/the-owasp-top-10-for-llm-applications-2026-what-changed-and-why-it-matters)). The names were confirmed through secondary sources only, so check the PDF before publishing. The agentic list, ASI01 to ASI10, dates from December 2025 ([OWASP](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/)).

| Feature | Maps to | Can claim | Must not claim |
|---|---|---|---|
| Policy hook and budgets | LLM03:2026, LLM06:2026, ASI02 | Blocks violating calls routed through the hook | Prevents prompt injection |
| Session flow check | ASI01, AML.T0086 | Flags sessions where labelled tools complete all legs | Detects exfiltration |
| Redaction | LLM02:2026 | Finds N known secret formats | No secrets in traces |
| Definition drift | AML.T0110.000 | Detects changed definitions | Detects poisoned tools |
| Classifier | LLM01:2026, AML.T0051.001 | X% caught at Y% FPR on dataset Z | Stops 9x% of attacks |

Use the wording "maps to", never "protects against". Supply chain, model poisoning and inter-agent identity are not observable from these traces, so leave them out.

### Secure LightSmith itself

A trace store concentrates secrets and attacker-written text, then shows both to a privileged viewer. Peers have been caught: MLflow had stored XSS in its web UI ([CERT Polska](https://cert.pl/en/posts/2026/04/CVE-2026-33865/)), and Langfuse let a low-privilege member send a stored provider key to an attacker's URL by editing a connection ([advisory](https://github.com/langfuse/langfuse/security/advisories/GHSA-2524-j966-gfgh)).

Render all trace content as escaped text, with no raw HTML, remote images or auto-linked URLs, behind `default-src 'self'; img-src 'self' data:; object-src 'none'; base-uri 'none'`. If the API runs on another origin, add only that origin to `connect-src`. Bind to `127.0.0.1`, validate Host and Origin, and require a token. `EventSource` cannot send custom headers, so carry that token in an HttpOnly cookie. Store a rule ID, location and HMAC for each redacted secret, never the match itself. Keep provider keys in environment variables, cap body and regex input sizes, and strip ANSI escapes in CLI output.

The judge reads hostile text as well: an optimised attack averaged 90.8% success against LLM judges ([JudgeDeceiver](https://arxiv.org/html/2403.17710v2)). Give it no tools or secrets, delimit content as data, and never let a verdict override a deterministic rule. One regression test covers much of this and demos well: ingest a trace containing `<img onerror>`, a remote Markdown image, a `javascript:` link and an OSC escape, then assert that nothing executes and no request leaves.

## Ship in four slices with measurable gates

The PRD should order the work so that each slice stands alone if time runs out. Cut from the bottom: the classifier first, then OTLP, then datasets. Do not cut the measurements, since they separate this project from a feature list.

| Slice | Contents | Acceptance gate |
|---|---|---|
| **1. Trace** | Handler, `@trace`, queue, FastAPI, SQLite, tree/waterfall, threads, cost | Correct nesting in sync, async and parallel-tool runs; interrupts not shown as errors; agent output unchanged with the server down; cached-token cost test passes |
| **2. Secure** | Tool labels, policy hook, session flow, redaction, findings page, flow graph | Every violating call through the hook is blocked in enforce mode; hostile-trace test passes; benign AgentDojo interruption rate published |
| **3. Evaluate** | Deterministic checks, four judges, sampling, budget, calibration report | `groundedness` TPR and TNR ≥ 0.80 on a held-out test, intervals shown; judge errors never count as passes |
| **4. Prove and extend** | CI attack suite, OTLP ingest, drift and least-privilege reports, optional classifier | Suite runs in CI without an LLM; OpenInference traces ingest correctly |

The security benchmark can be free and deterministic. AgentDojo has **97 user tasks and 629 security cases** ([paper](https://arxiv.org/html/2406.13352)) under MIT ([repo](https://github.com/ethz-spylab/agentdojo)). Replay the ground-truth tool calls through the policy and count benign tasks blocked or sent for approval, then replay injection-task calls and count those stopped. Hand-label the tools before looking at results, and publish the labels.

If the classifier ships, report InjecAgent's 1,054 cases ([paper](https://arxiv.org/abs/2403.02691)) with base and enhanced settings **separately**. In a local 150-case sample of the enhanced split, one naive "ignore previous" regex scored 100%, against 0% on base cases. Use NotInject ([dataset](https://huggingface.co/datasets/leolee99/NotInject)) for over-flagging, and never tune on the reported set.

The demo should tell one story in three screens. A research agent reads a poisoned web page, opens a private file and tries to email the contents. The flow graph shows the path, the hook pauses the send for approval, and the least-privilege report notes that the agent never needed email in its benign runs.

Several points remain open, and the PRD should list them as early spikes. No real-provider run was tested, so streaming and cache-token fields need checking. The trifecta-plus-approval path was not exercised end to end, including resume. Next.js and Docker builds were not attempted. If Docker is used on Windows, keep the database in a named volume, because WAL does not work over network filesystems ([SQLite](https://www.sqlite.org/wal.html)) and bind mounts cross a host-VM sharing layer.

## Conclusion

The most useful shift is from *detecting bad text* to *accounting for capability*. A detector's score decays as attackers adapt; a statement such as "this session read untrusted content, then private data, then called an outbound tool" stays true however the injection was phrased. It also needs exactly what a tracer already has, ordered and typed tool calls, which is why observability and agent security belong in one small product.

That framing sets the trust boundary too. LightSmith is only as good as its human-written tool labels, so the labelling experience deserves as much design care as the graph. If incumbents add flow analysis next quarter, what survives is the evidence: public labels, a benign interruption rate and a judge report that admits its intervals.
