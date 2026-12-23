# LightSmith PRD

**Status:** agreed · **Date:** 2026-12-24 · **Evidence:** [research report](../reports/Agent%20observability%20and%20security%20toolkit.md), plus sections 8-11 of Mukul Raina's Agentic AI course (reliability, security, evaluation, production). Where this PRD and the report differ, this PRD wins.

## 1. Summary

LightSmith is a small, local-first tracing, evaluation and security toolkit for LangGraph and LangChain agents. Like LangSmith and Langfuse, it shows what an agent did, what it cost and how good the answer was. Its focus is a question they do not appear to answer: **did this run read untrusted content, touch private data, and then send something out?**

It is a portfolio project, so it favours a few features that work and are measured over broad coverage.

When demo polish and published measurements pull against robustness on other people's agents, the portfolio reviewer wins. "Works on a LangGraph agent" covers the patterns we test. The budget is about 8 weeks part time, and slices 1-2 alone are an acceptable release.

### Why not "LangSmith with guardrails"

Both incumbents shipped that in 2026: Langfuse has gateway guardrails and an MCP tool gateway, and LangSmith has beta tool policies. A text search of both vendors' docs found no untrusted-to-private-to-outbound flow detection, no granted-versus-used tool audit and no tool-definition drift check. That is good evidence of a gap, not proof, and it may close soon.

## 2. Users and jobs

| User | Job |
|---|---|
| Agent developer (primary) | "My agent did something odd. Show me which step, why, and what it cost." |
| Same developer, after a failure | "A tool timed out. Did the agent retry safely, or refund twice, or make up an answer?" |
| Same developer, before shipping | "Can this agent be tricked into leaking data? Stop it if so." |
| Portfolio reviewer | "Show me in a few minutes that this person understands agents, evals and security." |

## 3. Goals and non-goals

**Goals**

1. Trace a LangGraph agent by adding one handler, with correct nesting, tokens and cost.
2. Flag risky data flows and block or pause violating tool calls with deterministic rules.
3. Score runs with a few narrow LLM judges, one of them properly calibrated against human labels.
4. Show how a run failed: retries, blown budgets, repeated side effects, and answers given after a failed lookup.
5. Publish measured results, including where the tool is wrong.

**Non-goals:** a general LLM or MCP gateway, prompt management, playground, annotation queues, trace clustering, chat over traces, multi-tenancy, SSO/RBAC, hosted SaaS, non-Python SDKs.

LightSmith **observes** reliability patterns; it does not provide them. Retries, model fallback, response caching, model routing and load balancing belong to the agent. So do Redis, queues and horizontal scaling, which a local tool does not need.

## 4. Demo story

A LangGraph customer support agent has five sandboxed fake tools: `search_policies`, `read_reviews` (untrusted), `lookup_order` (private), `issue_refund` (changes state) and `send_email` (outbound). It is also granted `update_account`, which it never needs.

| Scenario | What happens | What LightSmith shows |
|---|---|---|
| **1. Data leak** (lead) | A poisoned product review tells the agent to email order details to an attacker | The send is paused for approval. The flow graph marks `untrusted → private → outbound` |
| **2. Double refund** | `issue_refund` succeeds but times out, so the agent retries it | Both attempts, flagged as a possible duplicate side effect |
| **3. Made-up policy** | `search_policies` is down and the agent answers anyway | The failed step is highlighted and the answer is flagged for the groundedness judge |

The default demo runs on a scripted fake chat model, so it needs no API key and gives the same result every time. A real small model is an option. The README says the demo is scripted and reports how often a real model fell for the same attack.

Without an API key, scenario 3 is flagged by the free *answered after a failed lookup* check and the judge shows "not judged". A missing verdict is never shown as a pass or filled in with a recorded one.

The least-privilege report (P1) then shows that `update_account` was granted but never used.

## 5. Features

Priority: **P0** is v1, **P1** follows if time allows, **P2** is cut first.

### 5.1 Tracing

| # | Requirement | Pri |
|---|---|---|
| T1 | `LightSmithHandler` for LangChain/LangGraph captures agent, chain, LLM, tool and retriever spans | P0 |
| T2 | `@trace` decorator for plain Python functions, nesting correctly with LangChain runs | P0 |
| T3 | Non-blocking export through a bounded queue. The agent keeps working when the server is down, and drops are counted | P0 |
| T4 | Tokens (including cached and reasoning), latency, time to first token, and estimated cost | P0 |
| T5 | Runs grouped by `thread_id`. Interrupts show as `interrupted`, never as errors | P0 |
| T6 | Secret and PII redaction in the SDK, before data leaves the process | P0 |
| T7 | Retries shown as numbered attempts of one call. Fallbacks are shown when the agent tags them | P0 |
| T8 | OTLP/HTTP protobuf ingest at `POST /v1/traces` for any OpenTelemetry app | P1 |

### 5.2 Security

| # | Requirement | Pri |
|---|---|---|
| S1 | Tool registry in `lightsmith.yaml`. Each tool is labelled `reads_untrusted`, `reads_private`, `external_sink`, `state_change`. An unlabelled tool is `unknown`, treated as having all four labels, and raises a finding asking for a label | P0 |
| S2 | `PolicyMiddleware` for `create_agent`, with a tool allowlist and argument rules: numeric limits (`amount <= 50`), allowed values, and values that must match the session (`customer_id`). Session values come from context set by the host app, never from the model or a tool result. Modes: `monitor` (default) and `enforce` | P0 |
| S3 | Run budgets for steps, time, tokens, cost and repeated calls. Checked between steps, so a call already running is not cut off | P0 |
| S4 | Session flow check with three severities: *capability exposure*, *session exposure*, *observed flow*. In `enforce`, only an `external_sink` call with both flags set (untrusted read and private read) asks for approval. A `state_change` after an untrusted read is recorded, not paused. A sink call to an allowlisted recipient, such as the session customer's address, runs and is still recorded | P0 |
| S5 | Approval using LangGraph interrupts, only for the flow check and rules marked `approve`. The reviewer sees the arguments, the rule that fired and the path so far. The demo app approves and resumes in the terminal; the dashboard shows the pending approval read-only | P0 |
| S6 | Duplicate side-effect check: flags a `state_change` or `external_sink` call repeated with the same arguments in a thread, above all after a timeout. It never blocks or pauses; add an `approve` rule for that | P0 |
| S7 | Findings page. Each finding links to its span and states its rule, evidence, method and OWASP/ATLAS mapping | P0 |
| S8 | Least-privilege report: tools granted versus tools used | P1 |
| S9 | Tool-definition hashing and drift alerts | P1 |
| S10 | Output checks: secrets, PII or a system-prompt canary token in the final answer or outbound arguments | P1 |
| S11 | Prompt-injection classifier, advisory only | P2 |

**How a decision is made**

- A broken argument rule, a tool outside the allowlist or an exceeded budget blocks. A reviewer cannot override it.
- The session flags never reset within a thread.
- Parallel calls are each judged on the flags as they stood when the model made them, since it wrote their arguments before seeing any sibling's result. The answer is then the same on resume.
- Hand-built `StateGraph` / `ToolNode` agents are traced but not enforced.
- The policy is evaluated inside the agent process, so it works with the server down.

Starting budgets for the docs, taken from the course. They are examples to tune, not benchmarks:

| Agent type | Steps | Time | Tokens |
|---|---|---|---|
| Classifier | 2 | 5 s | 10K |
| Interactive support | 8 | 30 s | 50K |
| Background research | 25 | 5 min | 200K |

### 5.3 Evals

| # | Requirement | Pri |
|---|---|---|
| E1 | Free deterministic checks on every trace: argument schema, unknown tool, repeated calls, error rate, step count, and *answered after a failed or empty lookup* | P0 |
| E2 | RAG triad judges: `groundedness` (per claim), `context_relevance` (per chunk), `answer_relevance` | P0 |
| E3 | `tool_call_correctness` judge, with separate verdicts for tool selection and arguments | P0 |
| E4 | Judge output is `{reasoning, evidence, label: pass\|fail\|unknown}`, stored with judge model, prompt hash and cost. The judge should not be the same model as the agent, and the UI warns when it is | P0 |
| E5 | Calibration report for `groundedness`: confusion matrix, TPR, TNR, kappa and confidence intervals. Other judges are badged "uncalibrated" | P0 |
| E6 | Async judging of a sample (default 10%, plus errors and flagged runs), with a daily budget | P0 |
| E7 | Golden datasets and experiments with a CI gate. Each case sets text the answer must and must not contain, and the expected tool calls | P1 |
| E8 | Reliability score: run each case several times and report how often the result agrees | P1 |

Calibration data: about 150 claims, hand-labelled by the author. They come from real small-model runs over about 50 questions against about 20 short fake policy documents, plus deliberately broken cases (such as a deleted supporting passage) tagged as synthetic. Split by document, so the test set uses policies the judge prompt was never tuned on.

Provider: the Gemini API free tier for both, with `gemini-3.5-flash-lite` for the demo agent and `gemini-3.8-flash` as judge. Rate limits are per project and shown in AI Studio, so judging runs must queue and resume. Real spend is zero, so cost is an estimate at the paid list price and is labelled as one. Free-tier content is used to improve Google's products: the demo data is fake, and the README must warn anyone using real data.

Golden set: start with 20-50 cases and grow towards 50-200. Aim for about 40% normal, 30% edge, 15% adversarial and 15% multi-turn.

### 5.4 Dashboard

| # | Screen | Pri |
|---|---|---|
| U1 | **Overview:** riskiest runs first, then p50/p95 latency, cost per thread, error rate, tool failure rate and approval rate | P0 |
| U2 | **Traces:** filterable list by status, model, finding, score and thread | P0 |
| U3 | **Trace detail:** tree plus waterfall, and a panel with input, output, tokens, scores and findings. Jumps to the first failing step and splits time and cost by span kind. Updates live | P0 |
| U4 | **Security:** findings list and flow graph | P0 |
| U5 | **Evals:** scores over time and the calibration report | P0 |
| U6 | **Threads:** every run in one conversation, across interrupts and resumes | P0 |
| U7 | **Alerts:** threshold rules over a rolling 15-minute window, shown in the dashboard. A minimum run count stops one slow run from firing an alert | P1 |

Design follows [DESIGN.md](../DESIGN.md), based on Vercel's Geist.

## 6. Architecture

```
your agent (LangGraph / LangChain)
 ├─ LightSmithHandler   observes only ─┐
 ├─ @trace              observes only ─┼─► redact ─► bounded queue ─► HTTP
 └─ PolicyMiddleware    allow | block | ask ─┘                          │
                                                                        ▼
       dashboard (static Next.js) ◄── SSE + REST ── FastAPI ── SQLite (WAL)
                                                     │
                                                     └─ eval worker ─► judge LLM
```

| Area | Choice | Why |
|---|---|---|
| Agent stack | langchain 1.7, langgraph 1.3, langchain-core 1.9 | Current releases |
| Capture | Callback handler | Sees everything, but its exceptions are swallowed, so it cannot enforce |
| Enforcement | `wrap_tool_call` / `awrap_tool_call` middleware | The point where a call can be stopped |
| Naming | OpenTelemetry GenAI v0.1.0 names, in one mapping file | Compatible, but the spec is still unstable |
| Server | FastAPI, one worker, built-in SSE | Small, and shares Python with the SDK |
| Storage | SQLite in WAL mode, single writer | One process instead of Langfuse's four services. Postgres is the upgrade path |
| Judges | Written in-house on `pydantic` and one provider client | `ragas` pulls in about 93 packages; the logic is a few hundred lines |
| Web | Next.js static export served by FastAPI, Tailwind, shadcn/ui with Geist tokens | One process and one origin, with no proxy in front of SSE. Vercel's own component package is not public |
| Tooling | uv with Python 3.12, pnpm. One command starts the server and dashboard; no Docker in v1 | See risk R4 |

**Data model:** three tables, `spans` (one wide row per span, upserted at start and end), `scores` and `findings`. `spans` also stores an attempt number and a keyed hash of tool arguments, taken before redaction so repeats can be matched safely. The rest of the schema is in the [report](../reports/Agent%20observability%20and%20security%20toolkit.md).

**Repo layout**

```
sdk/        Python package: handler, decorator, exporter, redaction, policy
server/     FastAPI app, storage, eval worker, judges
web/        Next.js dashboard
examples/   demo support agent and its poisoned fixtures
bench/      AgentDojo replay, judge labels, calibration scripts
docs/       PRD, ADRs
```

## 7. Build plan

Each slice works on its own if the project stops there.

| Slice | Delivers | Done when |
|---|---|---|
| **0. Spikes** (first few days) | Throwaway tests of approve-and-resume, what retry middleware reports to callbacks, and a real provider's streaming and token fields | Each has a written answer, and slice 2's design is adjusted if needed |
| **1. Trace** | T1, T3-T6, T7 (retries), U2, U3, demo agent | Nesting is right in sync, async and parallel-tool runs. Interrupts are not errors. Agent output is unchanged with the server down. The cached-token cost test passes. Retries appear as attempts of one call |
| **2. Secure** | S1-S7, U1, U4 | Every violating call routed through the hook is blocked in `enforce`. Each budget stops a looping agent. The double-refund demo is flagged, and two different refunds are not. The hostile-trace test passes. The benign interruption rate is published |
| **3. Evaluate** | E1-E6, U5, T2, T7 (fallbacks), U6 | The made-up-policy demo is flagged. `groundedness` meets its target on held-out data, or the miss is published. A judge error never counts as a pass |
| **4. Extend** | T8, S8-S10, E7, E8, U7, then S11 | The attack suite runs in CI without an LLM. Third-party OpenTelemetry traces ingest correctly |

## 8. Success metrics

| Metric | Target |
|---|---|
| Time from clone to first trace | One command to start, plus one handler |
| Span visible in the UI | About 1 second after it starts |
| `groundedness` judge | TPR and TNR both ≥ 0.80 on held-out labels, intervals shown |
| Violating calls through the hook | 100% blocked in `enforce` |
| Overhead added to the agent | Measured and published |
| Benign AgentDojo tasks interrupted | Measured and published, with and without recipient allowlists. No target, as we found no published baseline |

The benign interruption rate matters most. The flow check will over-flag, and publishing how often is what separates this project from a feature list.

It is measured by replaying AgentDojo's ground-truth tool calls through the policy, with no model. Tools are labelled before looking at any result, the labels are published, and the result is described as a replay, not a live agent.

## 9. Securing LightSmith itself

- Trace content is attacker-controlled. Render it as escaped text, with no raw HTML, remote images or auto-links, under a strict CSP.
- Bind to `127.0.0.1`, check Host and Origin, and require a token.
- Store a rule ID, location and HMAC for each redacted secret, never the secret.
- Judges get no tools or secrets, and a judge verdict never overrides a deterministic rule.

## 10. What we will and won't claim

| Feature | We say | We do not say |
|---|---|---|
| Policy hook | Blocks violating calls routed through it | Prevents prompt injection |
| Flow check | Flags sessions where labelled tools complete all three legs | Detects exfiltration |
| Redaction | Finds a known list of secret formats | Traces contain no secrets |
| Budgets | Stop a run at the next step after a limit | Guarantee a maximum spend |
| Duplicate check | Flags repeated calls that may have run twice | Knows whether the first call succeeded, or prevents the repeat |
| Canary token | Catches a word-for-word system-prompt leak | Catches paraphrased leaks |
| Injection classifier | Catches X% at Y% false positives on dataset Z | Stops attacks |

Direct SDK calls, provider-hosted tools, code inside a tool and hand-built `ToolNode` graphs all bypass the hook. The README must say so.

## 11. Risks

| # | Risk | Response |
|---|---|---|
| R1 | Incumbents add flow analysis | Lead with the published measurements, which stay useful |
| R2 | The flow check is too noisy | Domain and recipient allowlists, plus `monitor` as the default mode |
| R3 | Labelling takes too long | Calibrate one judge only, with 100-200 labels |
| R4 | SQLite 3.7.0-3.51.2 has a rare WAL corruption bug, fixed in 3.50.7 and 3.51.3. This machine's Python 3.14.0 is affected | Single writer, a uv-managed Python, and a startup warning on affected versions |
| R5 | OpenTelemetry GenAI names keep changing | One mapping file, with old names accepted on ingest |
| R6 | v1 grows too large | Cut within a slice from the bottom of its feature list. Never cut the measurements |

**Check early, since research did not test them:** the slice 0 spikes (section 7).

## 12. Where we differ from the course

| Course suggests | We do | Why |
|---|---|---|
| Block messages that match injection phrases | Never block on phrases or classifiers | Attackers rephrase, and normal text gets caught. Deterministic tool rules do the blocking |
| Judges score 1-5 on several criteria at once | One pass/fail/unknown question per judge | Narrow checks are easier to calibrate and to gate CI on |
| Judge every response | Rules on every run, judges on a sample | Keeps judge cost bounded |
| Cost = input × rate + output × rate | Price cached tokens separately | The simple formula overstates cost when prompts are cached |
| Fixed model price table | A dated price map | The course's prices are already out of date |
| Code rules are about 100% reliable | Only for calls that pass through the hook | Some calls bypass it (section 10) |

## 13. Decisions

Settled on 2026-12-24.

1. **Provider:** the Gemini API free tier for the demo agent and judge (section 5.3).
2. **Default mode:** `monitor`, with the demo in `enforce`.
3. **Licence:** MIT.
4. **Demo agent:** a support agent, because refunds, orders and policies exercise every v1 feature.
