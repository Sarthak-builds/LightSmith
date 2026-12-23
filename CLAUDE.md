# LightSmith

Local-first tracing, evals and security for LangGraph/LangChain agents. A portfolio mini project: prefer the smallest thing that works and is measured.

**Status:** planning. No application code yet. Update this file when commands and packages exist.

## Learn while building

The user is learning along with this project: the code, the architecture and the concepts. This applies to every task, and ranks above finishing fast.

- Build step by step, one small piece at a time. Do not deliver a whole slice or ticket in one pass.
- Before each step, explain what we are about to build, why, and where it fits in the architecture. Define new concepts in plain words.
- After each step, walk through the important code, show how to run it and what to look for, then wait for the user before the next step.
- When there is a real design choice, give the options and trade-offs, not only the answer.

## Git: commit, push, merge

The repo is public, so anything pushed can be read by anyone.

- Branch from `main` for each ticket, named `<issue-number>-<short-name>`. Do not commit code to `main`. The first commit of the existing docs is the one exception.
- Commit after each step the user has been walked through: small, one idea each, in Conventional Commits form (`feat:`, `fix:`, `docs:`, `test:`, `chore:`).
- Before a commit, run the relevant tests and read the staged diff. Never commit secrets, keys, `.env` files or `spikes/`.
- Push only when the user asks. Never force-push `main`.
- Merge through a pull request that says `Closes #<issue>`. Merge only when the user says so, after tests pass and `/code-review` is done. Squash merge, then delete the branch.

## Read first

- `docs/PRD.md`: scope, priorities, slices and acceptance gates. Build in slice order, and do not build its non-goals.
- `DESIGN.md`: read before touching `web/`. Geist tokens and screen rules.
- `reports/Agent observability and security toolkit.md`: the technical reference, with SQL schema, OTel attribute names, cost formula, judge definitions and LangGraph pitfalls. Search it before researching again.
- `research_notes/`: raw notes behind the report. Open only when the report lacks a detail.

## Layout (planned)

`sdk/` Python package · `server/` FastAPI, storage, judges · `web/` Next.js · `examples/` demo agent · `bench/` AgentDojo replay and judge calibration

Python uses uv, pinned to 3.12. Web uses pnpm. The dev machine is Windows 11.

## Rules that are easy to break

**SDK**
- Never break or slow the host agent: no exceptions escape, no blocking I/O in callbacks, and drop spans when the queue is full.
- Callbacks observe only; LangChain swallows their exceptions. Enforcement goes in `wrap_tool_call` **and** `awrap_tool_call`.
- Telemetry fails open. Policy fails closed.
- Redact on a copy, before enqueueing. The agent must still see original values.
- `GraphBubbleUp` means `interrupted`, not `error`. A resume starts a new root run, so group by `thread_id`.
- `gen_ai.*` names live in one mapping file. The spec is unstable.

**Server**
- One uvicorn worker, and all SQLite writes through one connection.
- Spans arrive out of order. Upserts never replace a value with NULL or move a final status back to `running`.
- `input_tokens` already includes cached tokens, so subtract them before pricing. Unknown cost is NULL, never 0.
- Sum tokens and cost from `llm` spans only.

**Security**
- Trace content is attacker-controlled. No `dangerouslySetInnerHTML`, rendered Markdown, remote images or auto-links on it.
- Only deterministic rules block. Classifiers and judges advise.
- An unlabelled tool is `unknown`, never safe.
- Claim only what PRD section 10 allows. Say "maps to OWASP...", never "protects against".

**Evals**
- Judges return `pass | fail | unknown`. A judge error is never a pass.
- Store judge model and prompt hash on every score.
- Never tune a prompt on the held-out test split.

## Testing

- Tests use fake chat models, with no network or API keys. Mark real-provider tests separately.
- Cover sync, async and parallel tool calls for anything touching the handler or the policy hook.

## Skills

Installed in `.claude/skills/` and pinned in `skills-lock.json`. Update with `npx skills update -p`.

Matt Pocock's workflow, configured under "Agent skills" below.

| When | Skill |
|---|---|
| Unsure which skill fits | `/ask-matt` |
| Stress-test a plan and record decisions | `/grill-with-docs` |
| PRD slice to spec, then to tickets | `/to-spec`, `/to-tickets` |
| Build a ticket test-first | `/implement`, `/tdd` |
| Hard bug | `/diagnosing-bugs` |
| Before merging | `/code-review` |

Vercel's skills, for `web/` only: `vercel-react-best-practices`, `vercel-composition-patterns`, and `/web-design-guidelines` to audit UI changes.

## Agent skills

### Issue tracker

GitHub Issues in `Sarthak-builds/LightSmith` (public). No triage labels. See `docs/agents/issue-tracker.md`.

### Domain docs

Single-context. See `docs/agents/domain.md`.
