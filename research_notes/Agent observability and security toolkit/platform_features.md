# Platform features: LangSmith, Langfuse and peers (state as of 23 December 2026)

Reading notes:
- "Doc text search" means I downloaded the documentation pages linked from the vendor's own index (135 Langfuse docs pages, 184 LangSmith docs pages) on 23 Dec 2026 and searched the full text. It is good but not conclusive evidence of absence: indexes can be partial, and undocumented features would be missed.
- Much of the security surface below shipped between August and December 2026. **Any comparison article older than about November 2026 that says "Langfuse/LangSmith have no guardrails or tool policies" is out of date.**

## 1. What are the core features, and what is table stakes?

### Takeaway
Nested tracing, sessions/threads, scores, cost/latency, datasets + experiments, LLM-as-judge evals, prompt versioning and dashboards are commodity. In 2026 the leaders moved on to gateways, trace clustering, and AI assistants that read traces and open PRs, none of which a portfolio clone should chase.

### Cited Findings

**Langfuse**
- v4 went live 17 Aug 2026 (Cloud and self-host GA): AI Gateway, beta Skill Management, enhanced evals, combined search/filtering, improved trace and session views, alerts, Pulse charts, Halo assistant, v2 Observations and Metrics APIs — [Langfuse v4 changelog](https://langfuse.com/changelog/2026-08-17-langfuse-v4)
- Later releases (from the changelog index): evaluator template gallery (24 Aug), Responsive Timeline (28 Aug), redesigned session view (13 Oct), Skill Management (3 Nov), AI Gateway public beta (4 Nov), redesigned trace view (20 Nov), Topics clustering (24 Nov), gateway guardrails (27 Nov), unified trace/session view (1 Dec), trace-level evaluations beta (4 Dec), gateway rate limits (16 Dec), MCP Gateway (21 Dec) — [Langfuse changelog index](https://langfuse.com/llms-changelog.txt). The launch blog snippet gave 9 Nov for the gateway; the changelog entry says 4 Nov.
- Pricing: Hobby free (50k units/month, 30 days data access, 2 users); Core $29; Pro $199; Teams add-on $300; Enterprise $2,499/month. Overage $8 per 100k units, falling with volume. Every trace, observation, score and facet result is one unit. Annotation queues limited to 1 / 3 / unlimited; alerts 2 / 20 / 50 / 100 — [Langfuse pricing](https://langfuse.com/pricing)

**LangSmith**
- Pricing: Developer $0 (1 seat, 5k base traces/month), Plus $39/seat/month (10k base traces), Enterprise custom. Base traces kept 14 days, extended 180 days. Hybrid/self-hosting is Enterprise only — [LangSmith pricing](https://www.langchain.com/pricing)
- LangSmith Engine: an agent that analyzes production traces for recurring problems, diagnoses root cause, proposes fixes (often PRs), and creates dataset examples to test fixes. Default org spend limit 750 LSU/month (1 LSU = $1) — [Engine docs](https://docs.langchain.com/langsmith/engine), [pricing](https://www.langchain.com/pricing)
- 30+ evaluator templates covering safety, response quality, trajectory, user behavior and multimodal, usable online and offline — [LangChain blog](https://www.langchain.com/blog/reusable-langsmith-evaluator-templates)
- Annotation queues with custom reviewer views; evaluator spend caps; trajectory evals — [annotation queues](https://docs.langchain.com/langsmith/annotation-queues.md), [custom views](https://docs.langchain.com/langsmith/annotation-queue-custom-views.md), [evaluator spend](https://docs.langchain.com/langsmith/evaluator-spend.md), [trajectory evals](https://docs.langchain.com/langsmith/trajectory-evals.md)
- `langsmith replay` re-runs an app against failed production traces; MCP clients/servers can be traced with `wrap_mcp_client`, `configure_mcp()` or the experimental `langsmith mcp proxy` (Nov–Dec 2026) — [LangSmith changelog](https://docs.langchain.com/langsmith/changelog)

**Others (brief)**
- Phoenix 2026: tool-selection and tool-invocation evaluators (Feb), sandboxed code evaluators (May), PXI built-in agent (June, beta), PII Detection and other prebuilt evaluators (Jul–Sep), remote MCP server (Jul, beta), auth on by default (Nov). No alerting feature appears in its 2026 release notes — [Phoenix 2026 notes](https://arize.com/docs/phoenix/release-notes/2026.md)
- Braintrust: Loop (assistant), Topics (trace classification/clustering), time-window alerts, custom trace views, MCP server — [Braintrust docs index](https://www.braintrust.dev/docs/llms.txt)
- Laminar: transcript view, Signals (LLM-run failure detection with clusters, alerts, reports), record/replay debugger, labeling queues, SQL — [Laminar docs index](https://laminar.sh/docs/llms.txt)
- Opik describes itself as tracing, automated evaluations and production dashboards; its guardrails are covered in section 4 — [Opik repo](https://github.com/comet-ml/opik)
- Helicone: proxy-first "one line of code" logging — [Helicone repo](https://github.com/Helicone/helicone). See section 5 for its status.

### Inferences
Scope table for LightSmith (my judgment, derived from the above):

| Feature | Verdict | Why |
|---|---|---|
| OTLP/SDK ingestion, nested trace tree, typed spans | Must | The product does not exist without it |
| Token, cost, latency, error per span and rollup | Must | Present everywhere, cheap to build |
| Waterfall/timeline + tree | Must | Expected minimum trace UI |
| Session/thread grouping | Must (simple) | `session_id` plus a message view; no separate entity needed |
| Scores/findings attached to trace or span | Must | Also the natural home for security detections |
| Filters + one dashboard | Must (small) | A few fixed charts, not a widget builder |
| Agent graph | Should | High demo value; can be derived from span names/parents |
| Datasets + experiments | Should (thin) | Best used as an *attack regression suite*: dataset of attacks, run, pass rate |
| LLM-as-judge / rule evals | Should (thin) | One rule engine plus one judge is enough |
| Alerts | Could | A webhook on high-severity findings |
| Prompt management, playground, annotation queues, clustering, AI assistant, skill registry, general LLM gateway, SSO/RBAC/SCIM | Skip | High effort, undifferentiated |

### Gaps
- LangSmith's overage price per trace is not shown on the pricing page I read.
- I did not individually verify the prompt-management and playground docs of each product, nor Opik's full feature list.

## 2. What is each data model, how is Langfuse architected, and why ClickHouse?

### Takeaway
Everyone converges on "trace = tree of typed spans sharing a trace_id, optionally grouped by session, with scores attached". Langfuse's v4 lesson is the most useful design input: use **one wide, immutable observations table** with trace attributes copied onto every row, not a mutable `traces` table joined to `observations`.

### Cited Findings

**Langfuse model**
- Observations nest; a trace groups observations sharing a `trace_id`; `user_id`, `session_id`, `tags`, `metadata` are propagated to every observation. Storage is one observations table with trace attributes copied on each row. A session contains many traces — [data model](https://langfuse.com/docs/observability/data-model)
- Ten observation types: event, span, generation, agent, tool, chain, retriever, evaluator, embedding, **guardrail** — [observation types](https://langfuse.com/docs/observability/features/observation-types)
- Score: `name`, `value`/`stringValue`, `dataType` (NUMERIC, CATEGORICAL, BOOLEAN, TEXT), `source` (API, EVAL, ANNOTATION), `comment`, optional `configId`; attaches to exactly one of trace, observation, session or dataset run — [scores data model](https://langfuse.com/docs/evaluation/scores/data-model)

**LangSmith model**
- Organization > workspace > agent > environment (Production, Staging, Development, Local), each environment backed by a tracing project (older APIs: `project_name`/`session_id`). A run is comparable to an OTel span; a trace is a collection of runs, max 25,000; a thread is a sequence of traces linked by `thread_id` metadata; a trajectory is a flat, ordered, deduplicated list of human/AI/tool messages; feedback is a tag plus score bound to a run — [concepts](https://docs.langchain.com/langsmith/observability-concepts)
- `run_type`: chain, llm, embedding, prompt, tool, retriever, parser. `dotted_order` is a sortable hierarchical key of `<start_time>Z<uuid>` segments that encodes trace, parent and position. Fields include inputs/outputs, error, tags, token and cost fields, `first_token_time`, `feedback_stats`, `reference_example_id` — [run format](https://docs.langchain.com/langsmith/run-data-format)
- Naming trap: in LangSmith's API, `session_id` means the tracing *project*, not a conversation — [concepts](https://docs.langchain.com/langsmith/observability-concepts)

**Phoenix model note**
- Added `DECISION` spans for routers/classifiers in October 2026, and `DECISION` and `AGENT` annotator kinds in November — [Phoenix 2026 notes](https://arize.com/docs/phoenix/release-notes/2026.md)

**Langfuse architecture**
- Web (UI + API), Worker (async), optional AI Gateway, PostgreSQL (transactional data), Redis/Valkey (cache + queue), ClickHouse (traces, observations, scores), S3/blob (raw events, attachments). Flow: Web writes the batch to S3, queues only a reference in Redis, Worker reads S3 and writes ClickHouse, so events survive a brief database outage — [self-hosting](https://langfuse.com/self-hosting)
- Tracing data moved from Postgres to ClickHouse in v3 (December 2024) because dashboards and long-range table loads are large analytical scans — [engineering post, 10 Mar 2026](https://langfuse.com/blog/2026-03-10-simplify-langfuse-for-scale)
- Problems then hit on ClickHouse: SDKs sent multiple updates per operation, so `ReplacingMergeTree` needed full-row replacements and read-time dedupe (`FINAL`, `LIMIT BY`); trace–observation joins for questions like "cost per user" were slow or ran out of memory; S3 merge-on-read was expensive — [same post](https://langfuse.com/blog/2026-03-10-simplify-langfuse-for-scale)
- Fix: immutable, denormalized observations; `trace_id` becomes a correlation handle; session aggregation becomes `GROUP BY`; ordering key starts with project and time; list queries use a lean table with large fields truncated. S3 cost fell about 85% for some OTel-only users — [same post](https://langfuse.com/blog/2026-03-10-simplify-langfuse-for-scale)
- Langfuse Cloud became v4-only on 16 Nov 2026; self-hosted v3 gets security patches through January 2027 — [v4 changelog](https://langfuse.com/changelog/2026-08-17-langfuse-v4)

### Inferences
- LightSmith needs neither ClickHouse, Redis nor S3. SQLite or Postgres with one append-only `spans` table is defensible at demo scale, and citing Langfuse's v4 rationale makes it a reasoned decision.
- Suggested minimal schema: `spans(trace_id, span_id, parent_id, session_id, agent, type, name, input, output, model, tokens, cost, start, end, status, attributes)` plus `findings(span_id, trace_id, rule_id, severity, evidence, action, source)`. `findings` is a security-specialised version of Langfuse's Score.
- Security-specific span attributes incumbents do not document as first-class: content trust level, tool capability class, tool-definition hash, policy decision and reason.
- Ingest OTel spans rather than inventing a protocol; Langfuse is OTel-based, and this gives framework coverage for free.

### Gaps
- I did not verify the internal storage of LangSmith, Braintrust, Opik or Laminar.
- The current status of the OTel GenAI semantic conventions was not checked here.

## 3. What agent-specific views exist?

### Takeaway
Tree, timeline/waterfall, conversation/trajectory and session views are standard, graph views are common, and AI assistants over traces are now widespread. I found no documented view that overlays *security* meaning (trust, data flow, permissions) on an agent run.

### Cited Findings
- Langfuse: traces and sessions share one layout with Messages, tree, timeline and graph views — [unified view, 1 Dec 2026](https://langfuse.com/changelog/2026-12-01-unified-trace-session-view)
- Langfuse graph: Aggregated mode merges same-named steps into one node with a counter and shows loops as cycles; Expanded mode unrolls calls into a DAG. Shown only below 5,000 observations, and when there is a non-basic observation type, LangGraph metadata, or more than one distinct step — [agent graphs](https://langfuse.com/docs/observability/features/agent-graphs)
- Langfuse Timeline fits a whole run on one screen with color-coded types — [August update](https://langfuse.com/blog/2026-08-31-langfuse-august-update)
- LangSmith side panel: **Trajectory** (conversation incl. reasoning, tool calls, subagents), **Turns** (per-turn cards, needs `thread_id`), **Details** (run-level debugging) — [view traces](https://docs.langchain.com/langsmith/view-traces.md). A waterfall also exists per the [changelog](https://docs.langchain.com/langsmith/changelog); graph view is referenced there for Studio.
- Laminar: transcript is the default view, with sub-agents collapsed into cards — [Laminar docs index](https://laminar.sh/docs/llms.txt)
- Braintrust: Thread view and custom views — [view-mode page](https://docs.braintrust.dev/kb/open-trace-urls-in-a-specific-view-mode.md)
- Phoenix: trace-tree search and evals in the tree, session turns; no agent graph listed in the 2026 notes (older or separate features may exist) — [Phoenix 2026 notes](https://arize.com/docs/phoenix/release-notes/2026.md)
- Assistants: LangSmith Engine Chat ([docs](https://docs.langchain.com/langsmith/ask-engine.md)) and Polly, GA March 2026 ([blog](https://www.langchain.com/blog/polly-langsmith-ga)); Langfuse Halo, public beta on Cloud from 19 June 2026 ([changelog](https://langfuse.com/changelog/2026-06-19-langfuse-assistant-public-beta)); Phoenix PXI; Braintrust Loop

### Inferences
- Build three views: waterfall/tree, conversation, and a **security graph** where nodes are tools coloured by capability and edges show untrusted content or sensitive data moving toward an outbound tool. The third is the portfolio differentiator.
- Skip a chat assistant over traces; five vendors have one.

### Gaps
- I read docs, not live UIs, so view quality is not assessed.
- I could not confirm the current relationship between Polly and Engine Chat (possible rename or merge).

## 4. What built-in security features exist, and where is the real gap?

### Takeaway
Basic guardrails are **no longer a gap**: Langfuse ships gateway guardrails and MCP tool policies, and LangSmith ships gateway redaction, MCP tool block/approve policies and private-beta red teaming. What I could not find in either is agent-level security *analysis*: tool-definition scanning and drift, untrusted-to-sensitive-to-outbound flow detection, argument-aware policy, and least-privilege auditing from traces.

### Cited Findings

**Langfuse**
- Gateway guardrails (27 Nov 2026) block, redact or log on requests and responses: PII, secrets, keyword lists, custom regex, and prompt injection — [guardrails docs](https://langfuse.com/docs/gateway/features/guardrails)
- The built-in injection check is a **phrase/heuristic matcher** (instruction overrides, prompt extraction, jailbreak phrases, hidden Unicode); docs say it matches known phrases rather than novel attacks, can flag legitimate security text, and defaults to Log — [guardrails docs](https://langfuse.com/docs/gateway/features/guardrails)
- External options: Bedrock Guardrails, OpenAI Moderation, Lakera Guard, or a yes/no decision model. Response guardrails inspect tool-call arguments; tool outputs since the last model reply fall in the default "last turn" scope; Lakera receives chat roles so tool output is screened as untrusted — [guardrails docs](https://langfuse.com/docs/gateway/features/guardrails)
- MCP Gateway (21 Dec 2026): per-group/user/key allow and exclude patterns on `<server>:<tool>`, filtering `tools/list` and rejecting disallowed calls. Default policy is `*` for everyone. Calls become `TOOL` observations. The page describes no approval step, argument conditions or tool-description scanning. Local `stdio` servers are unsupported — [MCP Gateway docs](https://langfuse.com/docs/gateway/features/mcp-gateway)
- Outside the gateway, the security page still frames Langfuse as "ex-post evaluation", delegating runtime protection to LLM Guard, Lakera, NeMo Guardrails and others — [security page](https://langfuse.com/docs/security-and-guardrails)
- Masking: client-side functions, or in an OTel Collector before export; the page describes no server-side masking inside Langfuse — [masking](https://langfuse.com/docs/observability/features/masking)

**LangSmith**
- LLM Gateway (public beta) data policies redact secrets, and PII for selected organizations only. **Only outbound requests are scanned**; provider responses, system prompts, and tool-call arguments sent as a JSON string are skipped. Scanner errors fail open. Prompt-injection detection is not mentioned — [data policy](https://docs.langchain.com/langsmith/llm-gateway-data-policy.md)
- Tool Gateway (beta) policies: `FORBID` or `REQUIRE_APPROVAL`, matched on **caller and tool only**; unmatched calls are allowed; the caller approves their own request via MCP elicitation, so unattended agents cannot be approved — [policies](https://docs.langchain.com/langsmith/tool-gateway-policies.md)
- Tool Gateway traces hold metadata, credential used, outcome and blocking policy, but **never arguments or results**; the tool-call audit log is Enterprise only — [traces and audit](https://docs.langchain.com/langsmith/tool-gateway-traces.md)
- Red Teaming (private beta, Cloud only, waitlist) covers 10 classes including Instruction Hierarchy, Indirect Injection, Data Exposure, Auth Isolation, Tool Safety and Session Integrity (memory poisoning). Limits: 50 hypotheses, 2 probes each; Auth Isolation findings cannot be confirmed; external targets are single-turn and internal tool calls cannot be inspected — [red teaming](https://docs.langchain.com/langsmith/engine-red-teaming.md)
- The prebuilt Prompt Injection evaluator "Reads the input only" — [prebuilt evaluators](https://docs.langchain.com/langsmith/prebuilt-evaluators)

**Others**
- Opik: PII, topic, prompt-injection (1.5B-parameter Opik Guard) and custom-classifier rules are Enterprise-plan on Opik Cloud; the LLM-judge rule runs in the SDK and is not gated. Guardrail runs are logged as spans; the page does not mention tool calls — [overview](https://www.comet.com/docs/opik/guardrails/overview.md), [injection model](https://www.comet.com/docs/opik/guardrails/prompt-injection-model)
- Braintrust: SDK masking; ingestion and read-time redaction (public preview, Pro and Enterprise); field hiding (Enterprise) — [protect sensitive data](https://docs.braintrust.dev/admin/data-management/protect-sensitive-data.md). Injection detection is offered as a [cookbook](https://docs.braintrust.dev/cookbook/recipes/PromptInjectionDetector.md); I found no built-in blocking guardrail.
- Phoenix: PII Detection *evaluator* over chat, tool calls and retrieved content; no redaction or guardrail feature in the 2026 notes — [Phoenix 2026 notes](https://arize.com/docs/phoenix/release-notes/2026.md)
- Helicone: Prompt Guard (86M) and optional Llama Guard (3.8B); docs say OpenAI models only — [LLM security](https://docs.helicone.ai/features/advanced-usage/llm-security)
- Laminar: model-based PII redaction at ingest covering LLM messages and tool arguments/results; Scale/Enterprise on Cloud, or a self-hosted redactor service — [PII redaction](https://laminar.sh/docs/platform/pii-redaction.md)

**Absence check**
- Doc text search of 135 Langfuse and 184 LangSmith pages: zero hits in either for "rug pull", "taint", "trifecta", "exfiltrat*", "OWASP", "over-permission"/"excessive agency"/"unused tool or permission", or tool hash/pinning/fingerprint. "Poison" appears once, as memory poisoning in LangSmith red teaming. Page lists: [Langfuse docs index](https://langfuse.com/llms-docs.txt), [LangSmith docs index](https://docs.langchain.com/llms.txt)

**Adjacent tools that partly fill the gap**
- Snyk Agent Scan (Apache-2.0; formerly MCP-Scan) scans MCP servers and skills for prompt injection, tool poisoning/shadowing, untrusted content, private data and destructive capabilities. It says it does not log MCP tool-call contents, and its page mentions no trace UI. Component information is sent to a Snyk API — [snyk/agent-scan](https://github.com/snyk/agent-scan)

### Inferences

| Capability | Langfuse | LangSmith | Opening for LightSmith |
|---|---|---|---|
| PII/secret redaction | Yes (gateway) | Partial (outbound; PII gated) | Include basic; not a differentiator |
| Injection detection | Heuristic or third party | Evaluator + red team beta | Label *where* the injection entered (which tool result) and what it caused afterwards |
| Tool allow/deny | Yes, name patterns | Yes, caller + tool | **Argument- and context-aware** rules, e.g. deny email after reading untrusted web content |
| Human approval | Not documented | Caller self-approves | Small approval queue recorded in the trace |
| Tool-definition scan/drift | Not found | Not found | **Strong gap**: hash, diff, alert |
| Untrusted → sensitive → outbound flow | Not found | Not found | **Strongest gap**: per-session flow detection with graph |
| Least-privilege audit (granted vs used tools) | Not found | Not found | **Strong gap, cheap**: set difference over traces |
| Attack regression suite | Build your own from datasets | Private beta, Cloud | Open, local, runs in CI |

- Suggested positioning: "observability that explains the security story of an agent run", not "LangSmith with guardrails". Do not claim incumbents lack guardrails or tool policies.
- Caveat to state honestly: scanners and flow rules exist separately; the novelty is joining them to the trace. General web search also turned up no single open-source tool combining trace UI, flow tracking and tool-poisoning detection, but that was one search.
- Both tool gateways are weeks to months old and moving fast, so this gap could shrink within a quarter.

### Gaps
- Did not check closed-source security vendors or Datadog/Dynatrace/Splunk (outside scope).
- Could not confirm whether Langfuse model-call guardrails also apply to MCP Gateway traffic; the guardrails page lists only model endpoints.
- Absence for Braintrust, Opik, Laminar and Helicone rests on the security pages and indexes read, not a full text search.

## 5. Which are open source, under what licence, and what changed in 2026?

### Takeaway
Langfuse (MIT core), Opik, Helicone and Laminar (Apache-2.0) are open source; Phoenix is source-available (Elastic License 2.0); the LangSmith and Braintrust platforms are commercial. 2026 was a consolidation year: Langfuse, Arize and Helicone (twice) changed owners.

### Cited Findings

| Product | Licence | Stars (23 Dec 2026) | 2026 ownership |
|---|---|---|---|
| Langfuse | MIT except `ee/` directories — [LICENSE](https://raw.githubusercontent.com/langfuse/langfuse/main/LICENSE) | 38,968 — [repo](https://github.com/langfuse/langfuse) | Joined ClickHouse, January 2026 — [January update](https://langfuse.com/blog/2026-01-31-langfuse-january-update) |
| Phoenix | Elastic License 2.0; may not be offered as a managed service — [LICENSE](https://raw.githubusercontent.com/Arize-ai/phoenix/main/LICENSE) | 12,771 — [repo](https://github.com/Arize-ai/phoenix) | Arize bought by Dynatrace — [Dynatrace](https://www.dynatrace.com/news/blog/dynatrace-completes-acquisition-of-arize) |
| Opik | Apache-2.0 | 23,698 — [repo](https://github.com/comet-ml/opik) | No change found |
| Helicone | Apache-2.0 | 6,326 — [repo](https://github.com/Helicone/helicone) | Sold twice (below) |
| Laminar | Apache-2.0 | 3,585 — [repo](https://github.com/lmnr-ai/lmnr) | No change found |
| LangSmith | Platform commercial, self-host Enterprise only; SDK MIT | n/a — [pricing](https://www.langchain.com/pricing) | `langsmith-sdk` monorepo archived 16 Oct 2026, split into Python and JS repos — [repo](https://github.com/langchain-ai/langsmith-sdk) |
| Braintrust | Commercial | n/a | No acquisition found |

- Dynatrace's Arize deal: $915M, closed 1 October 2026 per [The New Stack](https://thenewstack.io/dynatrace-arize-agents-observability/) (figure and date read from search results, not the full article). Dynatrace says Phoenix remains available and that it will continue supporting it — [Dynatrace](https://www.dynatrace.com/news/blog/dynatrace-completes-acquisition-of-arize)
- Helicone: Mintlify bought it in March 2026 and put it in maintenance mode; Experiential Labs announced buying it on 6 December 2026 — [Dealroom](https://dealroom.co/news/179168-experiential-labs-acquires-llm-observability-startup-helicone/) (single secondary source for the second sale)
- Laminar's open-source build covers tracing, search, dashboards, SQL, debugger and evals; Signals, clustering and alerts need Cloud or an enterprise licence — [Laminar comparison article](https://laminar.sh/article/top-6-agent-observability-platforms) (from search extract)
- Vendor notes on Phoenix differ: Dynatrace calls it "open source", but ELv2 is not OSI-approved — [Moor Insights](https://moorinsightsstrategy.com/field-notes/dynatrace-arize-acquisition/)

### Inferences
- For study or reuse, Langfuse's non-`ee` code, Opik and Laminar are safe references; avoid copying Phoenix code into an MIT/Apache project.
- "Independent, local-first, permissive licence" is a mildly useful message given the acquisitions, but not enough alone: four projects already offer it.
- Release LightSmith under MIT or Apache-2.0.

### Gaps
- Braintrust's licence position was not checked on a licence page; described as commercial from its plan-gated docs.

## 6. What do users complain about?

### Takeaway
Independent evidence is thin. The best-supported complaints are heavy self-hosting and migrations (Langfuse), trace processing delay, UI/filter bugs, seat pricing and Enterprise-only self-hosting (LangSmith), and tools showing *what* happened but not *why* or whether to care.

### Cited Findings

**Langfuse**
- Most-reacted open issues include trace filters not working as expected ([#11874](https://github.com/langfuse/langfuse/issues/11874)), v4 root span rows showing $0.00 instead of trace cost ([#16077](https://github.com/langfuse/langfuse/issues/16077)), graph plotted incorrectly ([#9427](https://github.com/langfuse/langfuse/issues/9427)), user "Total cost" summing only the top 20 users ([#18210](https://github.com/langfuse/langfuse/issues/18210)), and a conflict with Google ADK's OTel context ([#8316](https://github.com/langfuse/langfuse/issues/8316))
- "Painful migration to Clickhouse from v2 to v3" — [HN, Jan 2026](https://news.ycombinator.com/item?id=46656836)
- A user reports a gap of up to a few minutes before traces are explorable — [HN, Oct 2026](https://news.ycombinator.com/item?id=50270795); a reply says this only affects outdated SDKs/endpoints — [HN](https://news.ycombinator.com/item?id=50274564)
- Limited graph customisation — [HN, Oct 2026](https://news.ycombinator.com/item?id=50270798)
- Counterpoint: a self-hoster says it "mostly just works" — [HN, Nov 2026](https://news.ycombinator.com/item?id=50437777)

**LangSmith**
- $39/seat/month, 14-day base retention and Enterprise-only self-hosting are facts from [pricing](https://www.langchain.com/pricing); competitors cite them as weaknesses, e.g. [Langfuse's comparison](https://langfuse.com/compare/langsmith) (biased)
- Long-discussed SDK issues: batch ingest failures ([#637](https://github.com/langchain-ai/langsmith-sdk/issues/637), 2024), traces stuck pending ([#453](https://github.com/langchain-ai/langsmith-sdk/issues/453), 2024), memory leaks ([#2009](https://github.com/langchain-ai/langsmith-sdk/issues/2009), Sept 2025). **Older than 2026; may be fixed.**

**Cross-product**
- A developer running an agent hundreds of thousands of times a month built an error-focused tool because it was "impossible to trace them" with the incumbents (self-promotional) — [HN, Aug 2026](https://news.ycombinator.com/item?id=49475787)
- Another builder: incumbents tell "which" agent failed, not "why" (self-promotional) — [HN, Sept 2026](https://news.ycombinator.com/item?id=49701608)
- Helicone's self-hosting docs called near-absent — [HN, Jan 2026](https://news.ycombinator.com/item?id=46657214)

### Inferences
- Cheap wins that answer real complaints: `docker compose up` or a single process with SQLite; spans visible within about a second; correct trace-level cost rollups; a findings-first landing page ("3 risky runs") rather than a raw trace table.

### Gaps
- No useful Reddit threads or structured review data were found; complaints here are anecdotes, not frequencies.
- A search summary attributed claims ("three engineer-weeks to handle 200 traces/s", "slow past 100k traces") to an Enterprise DNA article. The page as fetched did not contain them, so **they are excluded and should not be cited**.
