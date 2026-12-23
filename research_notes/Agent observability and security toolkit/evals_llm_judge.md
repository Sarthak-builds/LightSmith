# LLM-as-a-judge and agent/RAG evaluation practice (as of December 2026)

Method note: library behaviour below was read from source at shallow clones dated ragas `8c63f10` (2026-11-13), deepeval `3b6a94b` (2026-12-21), openevals `986f97a` (2026-12-23), agentevals `946ad15` (2026-07-13), phoenix `d3fc82f` (2026-12-22), trulens `498941a` (2026-12-14). Links point at the default branch, so may drift. Items marked "computed" are this researcher's own arithmetic, not sourced.

## What is the RAG triad, how is each part computed, how does RAGAS map, and what must a trace capture?

### Takeaway
The triad is three pairwise checks over (question, contexts, answer): question-context, context-answer, question-answer. None needs a reference answer, so all three run on production traces. Implementations with the same name differ materially (unit scored, scale, aggregation), so scores are not comparable across libraries.

### Cited Findings

**Definition and origin**
- TruEra created the RAG triad to evaluate hallucinations along each edge of the RAG architecture. Context relevance: each retrieved chunk should be relevant to the input query. Groundedness: split the response into claims and independently search for supporting evidence in the context. Answer relevance: relevance of the final response to the user input. — [TruLens docs](https://www.trulens.org/getting_started/core_concepts/rag_triad/)
- Independent practitioner framing gives the same three edges: C|Q, A|C, A|Q, and separates them from retrieval IR metrics (Recall@k, Precision@k, MRR), which need labelled query-document pairs. — [Husain/Shankar evals FAQ](https://hamel.dev/blog/posts/evals-faq/)

**TruLens computation (source)**
- All three default to an integer 0-3 judge score, normalised to 0-1 by `(raw - min) / (max - min)`, temperature 0. — [llm_provider.py](https://github.com/truera/trulens/blob/main/src/feedback/trulens/feedback/llm_provider.py)
- Context relevance: one judge call per chunk, 0 (irrelevant) to 3 (contains information that can answer the query); documented examples aggregate chunks with `np.mean`. The prompt tells the judge that long results should score equally well as short ones. — [llm_provider.py](https://github.com/truera/trulens/blob/main/src/feedback/trulens/feedback/llm_provider.py), [rag.py prompt](https://github.com/truera/trulens/blob/main/src/feedback/trulens/feedback/templates/rag.py)
- Groundedness: split the answer into sentences (NLTK `sent_tokenize` by default, optional LLM splitter), drop trivial statements, score each sentence 0-3 against the source, average. The judge must return the statement, the supporting evidence (or NOTHING FOUND / ABSTENTION), then the score. — [llm_provider.py](https://github.com/truera/trulens/blob/main/src/feedback/trulens/feedback/llm_provider.py), [rag.py prompt](https://github.com/truera/trulens/blob/main/src/feedback/trulens/feedback/templates/rag.py)
- Abstentions ("I don't know") get the maximum score by default; a separate "consider answerability" variant penalises abstaining on an answerable question. — [rag.py prompt](https://github.com/truera/trulens/blob/main/src/feedback/trulens/feedback/templates/rag.py), [llm_provider.py](https://github.com/truera/trulens/blob/main/src/feedback/trulens/feedback/llm_provider.py)
- Judge parse failures are excluded from the average and reported as a sentinel, because averaging them in "turns a judge failure into a model verdict". — [llm_provider.py](https://github.com/truera/trulens/blob/main/src/feedback/trulens/feedback/llm_provider.py)

**RAGAS computation (source) and mapping**

| Triad edge | RAGAS metric | Actual computation | Inputs |
|---|---|---|---|
| Groundedness (A vs C) | `Faithfulness` | LLM call 1 splits the response into atomic statements; call 2 gives a binary supported/unsupported verdict per statement against all contexts joined; score = supported / total; NaN if no statements | question, response, contexts |
| Answer relevance (A vs Q) | `AnswerRelevancy` | LLM generates 3 questions from the answer (default `strictness=3`); mean cosine similarity of their embeddings to the original question; forced to 0 if all generations flag the answer noncommittal | question, response, plus an embedding model |
| Context relevance (C vs Q) | `ContextRelevance` | Two differently worded prompts each rate all contexts joined as 0/1/2; divide by 2 and average | question, contexts |

— Sources: [faithfulness](https://github.com/vibrantlabsai/ragas/blob/main/src/ragas/metrics/collections/faithfulness/metric.py), [answer_relevancy](https://github.com/vibrantlabsai/ragas/blob/main/src/ragas/metrics/collections/answer_relevancy/metric.py), [context_relevance](https://github.com/vibrantlabsai/ragas/blob/main/src/ragas/metrics/collections/context_relevance/metric.py)
- RAGAS `ContextPrecision` is a related rank-aware metric: a binary usefulness verdict per chunk, then average precision over rank. It comes in versions judged against a reference answer or against the generated response. — [context_precision](https://github.com/vibrantlabsai/ragas/blob/main/src/ragas/metrics/collections/context_precision/metric.py)
- In the original paper, agreement with human pairwise preference was faithfulness 0.95, answer relevance 0.78, context relevance 0.70 (accuracy, WikiEval, 50 Wikipedia pages). Human annotators agreed with each other about 95% (faithfulness, context relevance) and 90% (answer relevance). — [RAGAS paper](https://arxiv.org/html/2309.15217)

**Other implementations**
- DeepEval scores each metric as the fraction of extracted items with a passing verdict. Its faithfulness metric lets "borderline" claims pass unless `penalize_ambiguous_claims` is set, and an empty verdict list scores 1. Contextual relevancy classifies each statement in the context as relevant or not. — [faithfulness.py](https://github.com/confident-ai/deepeval/blob/main/deepeval/metrics/faithfulness/faithfulness.py), [qag.py](https://github.com/confident-ai/deepeval/blob/main/deepeval/metrics/utils/qag.py)
- Phoenix faithfulness is one whole-response binary label, `faithful`/`unfaithful`, mapped to 1/0. — [Phoenix config](https://github.com/Arize-ai/phoenix/blob/main/prompts/classification_evaluator_configs/FAITHFULNESS_CLASSIFICATION_EVALUATOR_CONFIG.yaml)
- openevals ships prompts for groundedness, helpfulness and retrieval relevance; the caller picks boolean (default), continuous or discrete `choices` scoring. — [prompts/rag](https://github.com/langchain-ai/openevals/tree/main/python/openevals/prompts/rag), [llm.py](https://github.com/langchain-ai/openevals/blob/main/python/openevals/llm.py)

**How hard is groundedness judging?**
- On FaithBench (deliberately hard cases), the best zero-shot judge tested, o3-mini-high, reached 68.8% balanced accuracy. Adding human-annotated hallucination examples to the prompt (FaithJudge) raised it to 84.0%; GPT-4o went from 65.9% to 79.5%. — [FaithJudge, EMNLP 2025 industry](https://arxiv.org/html/2505.04847v2)
- TruLens reports groundedness F1 of 0.81 on an 11,000-example LLM-AggreFact holdout (vendor claim; the underlying Snowflake post returned 403 and was not verified). — [TruLens README](https://github.com/truera/trulens#readme)

**What a trace must capture**
- OpenTelemetry GenAI conventions (now in their own repository) define `gen_ai.retrieval.query.text`, `gen_ai.retrieval.documents`, `gen_ai.tool.definitions`, `gen_ai.tool.call.arguments`, `gen_ai.tool.call.result` and `gen_ai.tool.call.id`. — [semantic-conventions-genai](https://github.com/open-telemetry/semantic-conventions-genai/tree/main/docs/gen-ai)
- They also define an output shape for scores: event `gen_ai.evaluation.result`, with `gen_ai.evaluation.name` (required), `.score.value`, `.score.label`, `.explanation`, and `error.type`. It should be parented to the evaluated span, or carry `gen_ai.response.id`. Status is Development, not stable. — [event definition](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/registry/events/gen_ai.evaluation.result.md)

### Inferences
- Minimum RAG record: `question`, ordered `contexts[]` (text, document id, rank, retriever score) and `answer`. Also store the *exact* context placed in the prompt after truncation or reranking; judging against the raw retriever output will mis-score groundedness.
- For multi-turn traffic, store the standalone (rewritten) question. A follow-up such as "what about in 2024?" cannot be judged for relevance alone.
- Recommended definitions for the toolkit:
  - **Groundedness**: one structured call returning a list of `{claim, evidence_quote, supported: bool}`. Label = fail if any claim is unsupported; also keep the supported fraction for display. Verify in code that each `evidence_quote` is a substring of the context, a cheap check on judge fabrication.
  - **Context relevance**: binary per chunk in one batched call. Report both "any relevant chunk" (retrieval succeeded) and the fraction relevant (noise). A plain mean punishes high-k retrieval that still found the answer.
  - **Answer relevance**: direct binary judge "does the answer address the question?". Avoid the RAGAS question-regeneration method: it costs three LLM calls plus embeddings, and yields a cosine value with no natural threshold.
- Treat abstention as its own label rather than scoring it as grounded or relevant.
- The triad does not measure correctness: an answer can be faithful to a wrong document and pass all three.

### Gaps
- TruLens's published per-metric kappa/precision benchmarks could not be retrieved (Snowflake 403, old blog URL 404).
- No clean 2026 head-to-head of claim-level versus whole-answer groundedness judging was found.

## Which agent-specific evaluators matter, and how do the libraries implement them?

### Takeaway
Start with binary end-to-end task success, then add tool selection and tool arguments as step diagnostics. Do trajectory matching, loops and step counts in plain code. Judge individual spans, not one long trace: monolithic trace judging is demonstrably weak at localising errors.

### Cited Findings

**What to measure**
- Recommended two phases: (1) end-to-end task success, treating the agent as a black box with a precise success rule per task; (2) step-level diagnostics: tool choice, parameter extraction, error handling, context retention, efficiency (count steps, seconds, tokens), goal checkpoints. Tool name, arguments, result and resulting state should be separate checks, using code assertions where behaviour is objective. — [Evals FAQ](https://hamel.dev/blog/posts/evals-faq/)
- Anthropic advises grading what the agent produced rather than the exact path; rigid step-order checks give "overly brittle tests". Check the final environment state, not the agent's claim of success. Use deterministic graders where possible, LLM graders where needed. Run several trials: pass@k = at least one success in k, pass^k = all k succeed. — [Anthropic, Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

**Library implementations (from source)**

| Evaluator | Library | Method | Needs reference? |
|---|---|---|---|
| Trajectory match | agentevals | Deterministic. Modes `strict`, `unordered`, `subset`, `superset`; tool-argument mode `exact` (default), `ignore`, `subset`, `superset`, plus per-tool custom matchers. Returns a boolean. `strict` compares message roles and tool calls | Yes |
| Trajectory accuracy | agentevals / openevals | LLM judge; rubric is logical sense, clear progression, relative efficiency; optional reference | Optional |
| Tool selection | openevals `TOOL_SELECTION_PROMPT` | LLM judge over the whole thread | Optional |
| Tool selection | Phoenix `tool_selection` | LLM judge, binary correct/incorrect, per LLM span; checks best tool, tool exists, right number, none when not needed | No; needs available-tools list |
| Tool arguments | Phoenix `tool_invocation` | LLM judge, binary; explicitly ignores whether the tool was the right one; checks required fields, no invented fields, values match user intent, no unsafe content | No; needs tool schemas |
| Tool correctness | DeepEval `ToolCorrectnessMetric` | Deterministic comparison of called with expected tools (exact, ordered via weighted longest common subsequence, or best match); if `available_tools` is given, also an LLM selection score, taking the minimum | Yes |
| Argument correctness | DeepEval | LLM verdict per tool call; score is the fraction correct | No |
| Task completion | DeepEval | LLM extracts task and outcome, then gives a 0-1 float for alignment | No |
| Step efficiency | DeepEval | LLM extracts task, then scores 0-1 with a zero-tolerance rubric ("when in doubt", assume a step was unnecessary) | No |
| Loop detection | DeepEval `AgentLoopDetectionMetric` | Fully deterministic: repeated (name, args) calls weight 0.40, reasoning stagnation 0.35, call-graph cycles 0.25 | No |
| Tool call accuracy | RAGAS | Deterministic exact argument match x coverage penalty, multiplied by 0 or 1 for sequence alignment | Yes |
| Tool call F1 | RAGAS | Set precision/recall on exact (name, args) | Yes |
| Goal accuracy | RAGAS | LLM infers the end state, then a binary comparison with the reference or inferred goal | Both variants |

— Sources: [agentevals match.py](https://github.com/langchain-ai/agentevals/blob/main/python/agentevals/trajectory/match.py), [agentevals strict.py](https://github.com/langchain-ai/agentevals/blob/main/python/agentevals/trajectory/strict.py), [agentevals llm.py](https://github.com/langchain-ai/agentevals/blob/main/python/agentevals/trajectory/llm.py), [openevals tool_selection.py](https://github.com/langchain-ai/openevals/blob/main/python/openevals/prompts/trajectory/tool_selection.py), [Phoenix TOOL_SELECTION](https://github.com/Arize-ai/phoenix/blob/main/prompts/classification_evaluator_configs/TOOL_SELECTION_CLASSIFICATION_EVALUATOR_CONFIG.yaml), [Phoenix TOOL_INVOCATION](https://github.com/Arize-ai/phoenix/blob/main/prompts/classification_evaluator_configs/TOOL_INVOCATION_CLASSIFICATION_EVALUATOR_CONFIG.yaml), [DeepEval metrics](https://github.com/confident-ai/deepeval/tree/main/deepeval/metrics), [RAGAS collections](https://github.com/vibrantlabsai/ragas/tree/main/src/ragas/metrics/collections)
- RAGAS strict tool-call accuracy goes to 0 whenever the tool-name sequences differ, so one extra harmless call zeroes the score. — [tool_call_accuracy](https://github.com/vibrantlabsai/ragas/blob/main/src/ragas/metrics/collections/tool_call_accuracy/metric.py)
- TruLens provides LLM judges for logical consistency, execution efficiency, plan adherence, plan quality, tool selection, tool calling and tool quality. — [llm_provider.py](https://github.com/truera/trulens/blob/main/src/feedback/trulens/feedback/llm_provider.py)

**Evidence on judging traces**
- TRAIL: 148 human-annotated agent traces; when released (May 2025) the best model, Gemini-2.5-Pro, scored 11%. — [TRAIL](https://arxiv.org/abs/2505.08638)
- May 2026: newer frontier models as monolithic trace judges still localise poorly. GPT-5.4 scored 0.292 localisation accuracy on TRAIL/GAIA and 0.070 on TRAIL/SWE-bench. The same model used per span with bottom-up aggregation scored 0.823 and 0.860. Monolithic judges also lost 6-29% of traces to context overflow. The authors work on this commercially and compare baselines they reran, so treat the size as indicative. — [arXiv 2605.14865](https://arxiv.org/html/2605.14865)
- TruLens/Snowflake's Agent GPA (several specialised judges) reports catching 95% (267/281) of human-annotated errors on TRAIL/GAIA against 55% for the baseline trace judge. This is recall only, self-reported; the paper above notes the prompts were tuned on a custom dev split and results are not directly comparable. — [Agent GPA](https://arxiv.org/abs/2510.08847), [caveat](https://arxiv.org/html/2605.14865)
- Judge input matters more than expected. With 400 exactly labelled trajectories, a 14B judge shown only request and final reply had 34-76% recall on faults that never changed the reply, but its flag rate on the matching clean runs was identical, so real discrimination was zero. Told to check each step, it flagged every such fault and 0 of 100 clean runs (95% CI up to 3.6%). Authors recommend reporting *paired discrimination*: flag rate on faulty runs minus flag rate on their clean parents. Single model, synthetic testbed. — [trajectory-judge](https://arxiv.org/abs/2609.00038)

### Inferences
- Suggested set for a small toolkit (four to five LLM judges at most):
  1. `groundedness` (LLM, binary plus claim list)
  2. `context_relevance` (LLM, binary per chunk)
  3. `answer_relevance` (LLM, binary); could be dropped where `task_success` exists
  4. `task_success` (LLM, binary; use a code check when environment state is available)
  5. `tool_call_correctness` (one LLM call per tool-calling span returning two separate booleans, selection and arguments)
  6. Deterministic, free, run on every trace: JSON-schema validation of tool arguments, tool-name-exists, tool-error rate, repeated identical calls, step/token/latency counts, and trajectory match when a reference exists.
- Run schema validation before the argument judge. The LLM should only decide whether values match user intent.
- Do not ship an LLM "step efficiency" score. Raw step counts against a per-task baseline are more defensible than a 0-1 rubric that assumes doubtful steps are waste.
- `superset` (all required calls happened, extras allowed) is the sensible default trajectory check; use `strict` only where order is a policy requirement.
- A fault injector on known-good traces (swap a tool name, corrupt an argument, delete a supporting chunk, insert an unsupported claim) gives a cheap, labelled test set and a strong portfolio demo. It supplements human labels and does not replace them.
- Extra trace fields for agents: available tool definitions at each LLM call, tool call id/name/arguments/result/error, parent-child span ids, final output, and stop reason.

### Gaps
- No independent, cross-library accuracy benchmark for tool-selection or argument judges was found.
- Per-span judging of every step multiplies cost; the papers' cost figures were not extracted.

## What is known about LLM judge reliability?

### Takeaway
Judges are useful but not trustworthy by default. The best-supported levers are explicit criteria, labelled examples, a reasoning-capable model, narrow scope, and checking against humans. Classic position bias looks much weaker in newer models, while formatting bias and self-preference remain. "Binary always beats Likert" is a practitioner position, not a settled empirical result.

### Cited Findings

**Baseline agreement**
- GPT-4 agreed with human experts 85% of the time on non-tie MT-Bench votes, versus 81% human-human; 66% when ties and inconsistent votes are counted. — [MT-Bench paper](https://arxiv.org/html/2306.05685)
- On subjective rubrics, 42 judges agreed with one another as much as humans do, yet reached only 58-66% of human agreement; most of the gap closed on a rubric with a verifiable answer. Judge consensus is therefore not evidence of correctness. Indic-language benchmarks. — [Geometry of LLM-as-Judge, 2026](https://arxiv.org/abs/2606.03043)

**Position bias**
- 2023: when answers were swapped, judges gave consistent verdicts in only 23.8% (Claude-v1), 46.2% (GPT-3.5) and 65.0% (GPT-4) of cases with the default prompt. Few-shot examples raised GPT-4 to 77.5%. Mitigation: run both orders and only declare a win if both agree. — [MT-Bench paper](https://arxiv.org/html/2306.05685)
- 2026: position bias was at most 0.04 across five newer judges (Gemini 2.5 Pro/Flash, Claude Sonnet 4, GPT-4o, Llama 3.3 70B) on a small controlled set. — [Judging the Judges](https://arxiv.org/html/2604.23178)
- Counterpoint: on hard cases, even Gemini-2.5-Pro and GPT-5 failed to keep consistent preferences in nearly a quarter of comparisons. — [Sage](https://arxiv.org/abs/2512.16041)

**Verbosity and style bias**
- 2023 "repetitive list" padding attack fooled Claude-v1 and GPT-3.5 91.3% of the time and GPT-4 8.7% (23 answers). — [MT-Bench paper](https://arxiv.org/html/2306.05685)
- 2026: verbosity bias differs by model: +0.24 to +0.44 (prefers longer) for Llama and the Gemini models, -0.12 for Claude Sonnet 4, -0.04 for GPT-4o. Style bias (preferring markdown over identical plain prose) dominated: +0.76, +0.72, +0.68, +0.40, and +0.10 for GPT-4o, while humans picked markdown only 57% of the time. — [Judging the Judges](https://arxiv.org/html/2604.23178)

**Self-preference**
- 2023: GPT-4 favoured itself by 10% win rate and Claude-v1 by 25%, but the authors said the data could not establish bias. — [MT-Bench paper](https://arxiv.org/html/2306.05685)
- A later study found significant self-preference in GPT-4 and tied it to low perplexity: models prefer familiar text, whether or not they wrote it. — [Wataoka et al.](https://arxiv.org/abs/2410.21819)
- 2026, 20 models: stronger capability was often associated with larger self-preference; dimension-by-dimension structured evaluation reduced it. — [Quantifying Self-Preference Bias](https://arxiv.org/html/2604.22891)
- Practitioner counterweight: the same model is "usually fine" for scoped binary judgments if it matches human labels. — [Evals FAQ](https://hamel.dev/blog/posts/evals-faq/)

**Binary versus graded scales (sources conflict)**
- For binary: forces clearer thinking and more consistent labels; adjacent Likert points are subjective, need larger samples, and annotators hide in the middle. This is expert opinion. — [Evals FAQ](https://hamel.dev/blog/posts/evals-faq/). Eugene Yan likewise prefers binary outputs with precision/recall, because correlations translate poorly to production error rates. — [Eugene Yan](https://eugeneyan.com/writing/llm-evaluators/)
- Against, for holistic qualities: five-point ratings had the highest mean Spearman correlation with humans for all six judges, and beat binary decomposition in 31 of 36 contrasts. The authors still endorse binary for atomic verification and question-level diagnosis. — [Ask, Then Grade, NeurIPS 2026](https://neurips.cc/virtual/2026/161241)
- If graded: 0-5 gave the strongest human-LLM agreement and 0-10 the weakest, across six benchmarks and six judges; the best scale varied by task. — [Grading Scale Impact](https://arxiv.org/html/2601.03444v1)

**Reasoning, prompt detail and explanation order**
- Small Qwen 3 models (0.6-4B): thinking mode gave about 10 points higher accuracy at under 2x compute, while few-shot and similar add-ons gave modest gains at over 8x. — [Explicit Reasoning Makes Better Judges](https://arxiv.org/abs/2509.13332)
- Maths grading failures by GPT-4 fell from 14/20 (default) to 6/20 with chain-of-thought and 3/20 with a reference answer. — [MT-Bench paper](https://arxiv.org/html/2306.05685)
- Contrary evidence: chain-of-thought offers minimal gains once criteria are clear. — [Empirical Study of LLM-as-a-Judge](https://arxiv.org/abs/2506.13639). In 2026, across ten reasoning models, lower reasoning effort changed neither accuracy nor leniency. — [Design Choices study](https://arxiv.org/html/2610.05094)
- Same 2026 study: judges averaged 96.5% on binary correctness *with the ground-truth answer supplied*; detailed prompts cut leniency by 28.9 points; switching model moved leniency by up to 56.1 points. Model identity was the largest source of variance. Fewer than 8% of NLG papers using a judge validated it against humans (citing Yang et al.). — [Design Choices study](https://arxiv.org/html/2610.05094)
- Explanation before versus after the label: one controlled comparison found little accuracy difference. Explanation-first is a reasonable default, not a proven gain. — [Arize review](https://arize.com/blog/evidence-based-prompting-strategies-for-llm-as-a-judge-explanations-and-chain-of-thought/)

**Few-shot**
- GPT-4 judging QA against a reference: kappa 0.518 zero-shot, 0.627 few-shot, 0.725 with an added "don't overthink" instruction. That instruction badly hurt GPT-3.5, so prompt tricks do not transfer between models. — [PoLL paper](https://arxiv.org/html/2404.18796)
- Human-annotated failure examples gave the large FaithBench gains above (68.8% to 84.0%). — [FaithJudge](https://arxiv.org/html/2505.04847v2)

**Juries and repeated runs**
- A panel of three smaller models from different families (PoLL) scored kappa 0.763 / 0.906 / 0.867 on three QA sets versus GPT-4's 0.627 / 0.841 / 0.830, at over seven times lower cost. A single small model came close: Haiku 0.749 / 0.894 / 0.873, beating the panel on one set. — [PoLL paper](https://arxiv.org/html/2404.18796)
- On FaithBench, a three-model majority vote (80.7%) lost to the best single judge (84.0%). — [FaithJudge](https://arxiv.org/html/2505.04847v2)
- Identical prompt run three times: Krippendorff's alpha 0.33 (Llama 3.1), 0.63 (DeepSeek-R1), 0.79 (Qwen 3) on summary consistency. Majority of three added only about 1-2.5 points of balanced accuracy; turning sampling off slightly lowered accuracy. — [Rating Roulette](https://arxiv.org/html/2510.27106)

**Pairwise comparison**
- More stable than direct scoring for subjective qualities (tone, persuasiveness), but unsuited to faithfulness or instruction-following, where a response either passes or does not. — [Eugene Yan](https://eugeneyan.com/writing/llm-evaluators/)
- Combining position swap with a single reasoning-plus-rubric prompt gave Gemini 2.5 Flash 71.0% agreement (kappa 0.549) at about $0.001 per evaluation, versus Claude Sonnet 4 at 69.5% and about $0.015. — [Judging the Judges](https://arxiv.org/html/2604.23178)

**Structured output and prompt shape**
- openevals builds a JSON schema with `reasoning` before `score`; boolean by default. — [llm.py](https://github.com/langchain-ai/openevals/blob/main/python/openevals/llm.py)
- Anthropic: give the judge an "Unknown" way out, use structured rubrics, and use an isolated judge per dimension. — [Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

**Source to avoid**
- arXiv 2606.19544 ("Reliability without Validity", claiming verbosity bias has nearly vanished across 21 models) still surfaces in search. arXiv administrators withdrew it in November 2026 for not meeting content quality standards. Do not cite it. — [arXiv record](https://arxiv.org/abs/2606.19544)

### Inferences
- Binary fits this toolkit because its checks are atomic (is this claim supported, was this tool right) and gating needs a decision. Justify it on those grounds, not as universally more accurate.
- Pairwise belongs only in an optional "compare two experiment versions" feature. Single-trace scoring avoids position bias altogether.
- Default judge design: one criterion per prompt; explicit pass and fail conditions; two to four labelled examples including a borderline fail; schema `{reasoning, evidence, label: pass|fail|unknown}`; instruct that length and formatting are irrelevant; delimit trace content as untrusted data, since evaluated text can contain prompt injections.
- Pin the judge model and version, hash the prompt, and store both on every score. Model identity is the largest variance source, so a judge swap invalidates the trend line and needs revalidation.
- Skip juries in v1. Gains over a good single judge are small or negative in the evidence above. Offer `n_repeats` majority vote for gating runs only.
- Do not rely on temperature 0 for validity; it hides variance and does not remove it.

### Gaps
- Most bias figures come from chat-preference benchmarks and models one or more generations old. Transfer to binary groundedness or tool-call judging with late-2026 models is untested in the sources found.
- No strong 2026 isolation of structured-output constraints on judge accuracy was found.

## How do you validate a judge against human labels?

### Takeaway
Label 100-200 examples per failure mode, split train/dev/test, tune on dev, report TPR and TNR once on test with confidence intervals, and add Cohen's kappa for context. Then use TPR/TNR to correct observed failure rates in production.

### Cited Findings
- Label 100 to 200 examples per failure mode, from a trusted domain expert. Split 10-20% train (may appear in the prompt), 40-45% dev, 40-45% test, with ideally 30-50 passes and 30-50 fails in *both* dev and test. — [Evals FAQ](https://hamel.dev/blog/posts/evals-faq/)
- Convention there: positive = a failure is present. TPR = share of real failures caught; TNR = share of good outputs correctly passed. If failures are rare, even a small false-alarm rate creates many unnecessary reviews. Test much worse than dev signals overfitting; then you need a fresh test set. — [Evals FAQ](https://hamel.dev/blog/posts/evals-faq/)
- One trusted expert is often enough. With several annotators, label a shared set independently, measure Cohen's kappa, and refine the rubric. — [Evals FAQ](https://hamel.dev/blog/posts/evals-faq/)
- Kappa = (p_o - p_e) / (1 - p_e); the PoLL authors read above 0.8 as strong and above 0.6 as moderate, noting that opinions vary. — [PoLL paper](https://arxiv.org/html/2404.18796)
- Raw accuracy flatters: human-human accuracy of 0.827 on MT-Bench corresponded to an alpha of only 0.478. — [Rating Roulette](https://arxiv.org/html/2510.27106)
- For binary verdicts, Pearson, Spearman, Kendall tau-b, phi and Matthews correlation are the same statistic, so reporting several adds nothing. How abstentions, invalid outputs and pooling are handled moved one benchmark's accuracy from 0.551 to 0.899 and carried kappa across zero. State the protocol. — [Agreement Measurement for Rubric-based LLM Judges](https://arxiv.org/html/2606.00093)
- Raw judge pass rates are biased. The Rogan-Gladen correction is `theta = (p_observed + q0 - 1) / (q0 + q1 - 1)`, where q1 is the probability of correctly judging a positive and q0 of correctly judging a negative. The confidence interval must include uncertainty from both the test and the calibration sets. — [How to Correctly Report LLM-as-a-Judge Evaluations](https://arxiv.org/html/2511.21140)
- Decision-model scores should not be used at a default 0.50 threshold; tune it on labels. Suggested floor for automated alerting in that worked example: 80% on both precision and recall. — [Husain, decision-model evals](https://hamel.dev/blog/posts/decision-model-evals/)

### Inferences

**Minimal calibration workflow**
1. Read about 100 diverse traces and write one-line failure notes; choose failure modes that actually occur.
2. For each chosen judge, label pass/fail plus a reason, blind to the judge's verdict. Enrich with targeted sampling and injected faults until fails reach 30+, and tag which are synthetic.
3. Stratified split 15/42/43, grouped by source document or conversation to prevent leakage. Commit split files.
4. Write the prompt with 2-4 train examples. Iterate on dev by reading disagreements; fix wrong human labels openly.
5. Freeze prompt, model and threshold. Run test once. Report the confusion matrix, TPR, TNR, kappa, the `unknown`/parse-error rate, Wilson intervals, and self-agreement over three runs.
6. Re-run validation on any change of judge model, prompt or application domain, and spot-check a small labelled batch monthly.

**Sample-size reality (computed, Wilson 95% interval for an observed rate of 0.90)**

| Examples in that class | Interval |
|---|---|
| 20 | 0.70 to 0.97 |
| 30 | 0.74 to 0.97 |
| 50 | 0.79 to 0.96 |
| 100 | 0.83 to 0.95 |
| 200 | 0.85 to 0.93 |

So a 50/50 test set supports "roughly 80% or better", not "90% accurate".

**Kappa depends on prevalence (computed)**: a judge with TPR = TNR = 0.90 gets kappa 0.80 at 50% failures, 0.59 at 10% and 0.43 at 5%; precision falls to 0.50 and 0.32. Report TPR/TNR first, and always state prevalence beside kappa.

**Correction example (computed)**: with failure as positive, 15% flagged, TPR 0.85 and TNR 0.92, corrected failure rate = (0.15 + 0.92 - 1) / (0.85 + 0.92 - 1) = 9.1%. If TNR were 0.85 the estimate would be 0%: every flag is explainable as a false alarm.

- Suggested acceptance bar for a portfolio project: test TPR and TNR point estimates both at least 0.80, lower bounds shown. This is a judgement call, not a standard.

### Gaps
- No universally accepted TPR/TNR or kappa threshold exists in the sources; published cutoffs are conventions.

## Online versus offline evals, sampling, cost control, datasets, and regression gating in CI?

### Takeaway
Offline: small curated dataset, mostly deterministic checks, gates merges. Online: asynchronous, reference-free, sampled, for finding new failures and tracking rates with intervals. Production failures feed the offline set.

### Cited Findings
- CI datasets are small (often 100+ examples), purpose-built from core features, past bugs and known edge cases. Because they run often, favour assertions over LLM judges. Production evaluation samples live traces asynchronously, leans on reference-free judges, and should track confidence intervals; investigate if the lower bound crosses the threshold. Add newly found failures to CI. — [Evals FAQ](https://hamel.dev/blog/posts/evals-faq/)
- Example policy: cheap checks on every trace, expensive judge on a nightly sample. Keep some random traces in every review batch even when using targeted sampling. — [Evals FAQ](https://hamel.dev/blog/posts/evals-faq/)
- 20-50 simple tasks drawn from real failures is a great start for agents. Regression evals should sit near 100%; capability evals start low and can graduate into the regression suite. — [Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- Guardrails are synchronous and must be fast with very few false positives; an LLM judge should almost never be used there. — [Evals FAQ](https://hamel.dev/blog/posts/evals-faq/)
- LangSmith online evaluators offer filters, a sampling rate (0.1 = 10% of matching traces), backfill over past runs, and a weekly spend limit per evaluator that pauses evaluation when reached. — [LangSmith docs](https://docs.langchain.com/langsmith/online-evaluations-llm-as-judge)
- Langfuse rules define filters, sampling rate and evaluators. It cites a typical cost of $0.01-0.10 per assessment, and suggests targeting observations instead of whole traces and using cheaper judges for simple checks. — [Langfuse docs](https://langfuse.com/docs/evaluation/evaluation-methods/llm-as-a-judge)
- A new low-cost class exists: "decision models" that return a probability instead of text (Jev, Perplexity Decider, OpenAI Decisions, others). On 100 traces, Decider cost 0.82 cents per 100 evals at F1 0.79, and OpenAI Decisions 3.72 cents at F1 0.87. One small dataset, with tuned thresholds. — [Husain](https://hamel.dev/blog/posts/decision-model-evals/). They return no explanation. — [Phoenix evaluators.py](https://github.com/Arize-ai/phoenix/blob/main/packages/phoenix-evals/src/phoenix/evals/evaluators.py)
- DeepEval gates CI by failing a pytest `assert_test()` when a metric is under threshold. Cases can be marked `flaky` to warn only. Comparing against a prior good run requires its hosted Confident AI service. — [DeepEval docs](https://deepeval.com/docs/evaluation-unit-testing-in-ci-cd)

### Inferences
- **Online policy**: deterministic checks on 100% of traces. LLM judges on a configurable sample (for example 5-10%), plus every trace with an error, negative feedback, repeated calls or outlier length. Store `sample_reason` and compute quality rates from the random stratum only; mixing in targeted traces biases the rate.
- **Cost controls, in rough order of value**: skip judges when a deterministic check already failed; cache on hash(judge model, prompt version, inputs); one structured call for all claims or chunks; a daily budget cap that stops judging and records skips; batch or off-peak tiers; a cheaper judge only after revalidation. Show evaluator spend separately from application spend.
- **Data model**: `dataset(version)`, `example(input, reference?, metadata)`, `experiment(dataset version, app version, config)`, `run(example, trace_id)`, `score(run, evaluator, evaluator version, label, value, explanation, error, cost)`.
- **CI gate that respects noise**:
  - Hard gate: any failure of deterministic checks or of the must-pass regression examples.
  - Soft gate: compare paired per-example results with the stored baseline; block only when newly failing minus newly passing examples exceeds a set count, or an exact McNemar test is significant. Print the flipped examples.
  - Do not gate on a mean score moving slightly. On 100 examples, one flip is one point, inside judge and model noise.
  - Judge error or `unknown` is never silently a pass; fail the job if the evaluator error rate exceeds a small limit.
  - Run the LLM-judge suite on a label or nightly; run deterministic checks on every push.
- Emit scores as OTel `gen_ai.evaluation.result` events for interoperability, isolated behind one adapter because the convention is still in Development.

### Gaps
- No published evidence was found for an optimal sampling percentage; vendor numbers are illustrative.
- Langfuse's cost range is a generic vendor estimate and will not match small-model pricing.

## Build versus reuse: own judges or wrap a library?

### Takeaway
Write the few judges yourself on a thin typed layer, and offer optional adapters. The metric logic is small; the libraries bring heavy dependency trees, and the real value (prompt fit and calibration) cannot be imported.

### Cited Findings

| Package | Version (date) | License | Direct deps | Resolved packages (Python 3.12) | Notes |
|---|---|---|---|---|---|
| ragas | 0.4.4 (2026-11-14) | Apache-2.0 | 21 | 93 | Pulls langchain, datasets, openai, instructor; usage tracking is opt-out |
| deepeval | 4.3.7 (2026-12-01) | Apache-2.0 | 31 | 82 | Pulls pytest plugins, grpcio, posthog; telemetry is opt-out |
| openevals | 0.2.6 (2026-12-06) | MIT | 5 | 49 | Requires langchain, langchain-openai, langsmith |
| agentevals | 0.0.9 (2025-07-24) | MIT | 1 | 50 | Depends on openevals; no PyPI release for 17 months, though the repo is still pushed to |
| trulens-feedback | 2.17.2 (2026-12-14) | MIT | 7 | 49 | scikit-learn, scipy, nltk |
| arize-phoenix-evals | 5.1.2 (2026-12-18) | Elastic-2.0 | 9 | 20 | Lightest of the triad/agent suites; not OSI open source |
| autoevals | 0.6.2 (2026-12-13) | not stated in PyPI metadata | 4 | 10 | Light; not reviewed in depth |

— Direct dependencies, dates and licenses from PyPI: [ragas](https://pypi.org/project/ragas/), [deepeval](https://pypi.org/project/deepeval/), [openevals](https://pypi.org/project/openevals/), [agentevals](https://pypi.org/project/agentevals/), [trulens-feedback](https://pypi.org/project/trulens-feedback/), [arize-phoenix-evals](https://pypi.org/project/arize-phoenix-evals/), [autoevals](https://pypi.org/project/autoevals/). Resolved counts measured with `uv pip compile` on 2026-12-23, including the package itself. For comparison, `pydantic` alone resolves to 5.
- Elastic License 2.0 allows use, modification and redistribution, but forbids offering the software as a hosted or managed service, and requires passing on the terms. — [Phoenix LICENSE](https://github.com/Arize-ai/phoenix/blob/main/LICENSE)
- Opt-out switches: `DEEPEVAL_TELEMETRY_OPT_OUT` and `RAGAS_DO_NOT_TRACK`. — [deepeval settings.py](https://github.com/confident-ai/deepeval/blob/main/deepeval/config/settings.py), [ragas _analytics.py](https://github.com/vibrantlabsai/ragas/blob/main/src/ragas/_analytics.py)
- Practitioners warn against off-the-shelf metrics as quality measures: they "create false confidence". Generic scores are acceptable for finding traces worth reading. For the RAG edges specifically: do not just use stock prompts; run error analysis, label, and measure the judge. — [Evals FAQ](https://hamel.dev/blog/posts/evals-faq/)

### Inferences
- **Recommendation: build.** Core dependencies: `pydantic` plus one provider client behind a small `Judge` protocol. Each judge is a versioned prompt file, an output schema and a pure scoring function. Expect a few hundred lines in total.
- Port the *ideas* of agentevals' four match modes (short, deterministic, MIT) instead of depending on it. If prompt text is adapted from openevals, agentevals or TruLens (MIT) or RAGAS/DeepEval (Apache-2.0), keep the notices. Avoid copying Phoenix prompt text into an MIT or Apache project, since ELv2 terms would follow it.
- Offer optional extras (for example `[ragas]`, `[deepeval]`) only as adapters that turn a library result into the project's `Score`. Useful in a benchmark page: "our judge versus RAGAS faithfulness on the same labelled set" is stronger portfolio evidence than wrapping alone.
- What makes the project defensible is a published calibration report per judge (labels, confusion matrix, intervals, known failure cases), not the number of metrics.

### Gaps
- Install size and import time were not measured; package counts are a proxy.
- autoevals' license was missing from the metadata field checked; verify in its repository before use.
