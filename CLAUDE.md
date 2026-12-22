# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Status

v0.4.0 is released: recording, replay, budgets and routing, and the approval gate. `CHANGELOG.md` lists what shipped. `docs/` is the spec, and it is local only (gitignored), never committed. Read the relevant doc before implementing a component, and flag any change that departs from it instead of silently diverging.

- `docs/Architecture.md`: components, key flows, release mapping (v0.1 to v0.4), ADRs 001 to 007
- `docs/FDD.md`: functional requirements (FR-R*, FR-P*, FR-B*, FR-G*) with acceptance criteria
- `docs/SDD.md`: package layout, data model, cassette format, matching, policy file, failure table, testing strategy

`docs/PLAN.md` tracks the work: every change maps to one plan row (with its FR ids and SDD section). Before starting work that has no row, or that departs from the spec, stop and ask; once decided, update the spec and the plan in the same change. Update the row's status when it lands. Commit bodies name the plan row and FR ids.

Every release planned in `docs/` (v0.1 to v0.4) has shipped. New features need a plan row first.

## Commands

```bash
uv run ruff format . && uv run ruff check --fix .
uv run pyright            # strict; must be clean
uv run pytest
```

ruff excludes `docs/` on purpose (it would reformat the specs' code blocks).

## Stack and dependencies

- Python 3.11 to 3.13. Package `flight_recorder` under `src/` (uv's lib layout), CLI command `fr`, module layout as in SDD. The distribution (PyPI, GitHub repo) is `ai-flight-recorder`; the import stays `flight_recorder`, set by `module-name` in pyproject.
- Tooling: uv, ruff, pyright **strict**, pytest.
- The only core runtime dependency is pydantic v2. Use stdlib `argparse` (CLI), `tomllib` (policy file), `sqlite3` (index), `contextvars` (run context). `httpx` for webhooks only.
- Integrations (`openai`, `anthropic`, `langchain`, `mcp`) and `opentelemetry-sdk` are optional extras: import them lazily, never from core modules.
- Don't add dependencies (no YAML, no mocking libraries) without flagging it.

## Invariants

- Interception is invisible: return or re-raise exactly what the real call produced (same exception type and message), and yield stream chunks unchanged as they arrive.
- Recording, export and routing **fail open**: a write, exporter or budget/routing error logs once per run and lets the agent continue unchanged.
- The action gate **fails closed**: an error in gate evaluation or an unavailable approval store denies irreversible calls (reads still allowed). Unclassified tools are irreversible.
- Invalid policy raises `PolicyError` at startup, never mid-run. All public errors subclass `FlightRecorderError`.
- `fr.wrap(client)` wraps the instance; global SDK patching (`fr.instrument()`) is opt-in only.
- LangChain adapters wrap tool and model objects. Callbacks are for metadata only, since they can't replay or block a call.
- JSONL cassettes are the source of truth; the SQLite index must be rebuildable from them. Write keys in a fixed order so re-recording an unchanged run only changes volatile fields.
- Never guess cost: a model missing from the pricing table records `cost: null` and warns once.
- Redaction runs before anything is persisted or exported. OTel content capture is off by default.
- Policy `when` conditions use a whitelisted AST evaluator, never `eval()`.
- No network calls besides the user's own model/tool calls, their configured exporter and webhook. No telemetry.
- Interception overhead budget: under 2 ms median per call (excluding I/O).

## Testing

- The "reference agent" is a small LangGraph agent in `dogfood/`, whose tools come from Heptapod's tool registry. Heptapod is the user's own project (https://github.com/swap-mitra/heptapod, local checkout `../adapter-kit`). It needs Python 3.12+ and Heptapod's mock backends, so it runs as a separate dogfooding suite, never in the unit tests. Heptapod's own `agent/runtime.py` loop is not the reference agent.

- SDK contract tests run against the real OpenAI and Anthropic SDKs with the mock transport of the HTTP library each uses (openai 3.x uses `httpx2`, so `httpx2.MockTransport`).
- Every row of the SDD failure table gets a fault-injection test.
- Argument normalisation gets property-based tests.
