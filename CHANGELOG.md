# Changelog

All notable changes to the `sentry-instrumentation` skill are documented
here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
version numbers follow [SemVer](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- The skill's description is 981 characters, within the Agent Skills limit of
  1,024. At 1,111, pi warned on load, and stricter installers can skip it.
  Every trigger phrase is kept.

### Planned

- TypeScript / Node reference implementation (`examples/typescript/`).
- `adapters/continue.md` + `adapters/windsurf.md` field-testing.
- `ci/` workflow templates for GitHub Actions, GitLab CI, pre-commit.

## [2.0.0] — 2026-11-16

Aligns the skill with Sentry's Application Metrics model. **Breaking**
for projects that copied the Python reference: see "behaviour of the
Python reference" below, in particular the latency unit default.

### Changed — aligned with Sentry's Application Metrics model

The skill was written against a time-series cost model (one billable
series per distinct tag combination). Sentry's Application Metrics
stores full events and bills by data volume. Full source-by-source
audit: [`docs/application-metrics-audit.md`](docs/application-metrics-audit.md).

- **New attribute model.** `tags=` stays a closed set (group-by
  dimensions for dashboards and alerts). New `context=` on every
  `MetricDef` constructor and every `emit_*` helper carries declared,
  free-valued debug ids (`account_id`, `project_id`, …).
  High-cardinality ids are no longer banned from metrics; they are
  banned from `tags=`. Free-form text, exception strings and personal
  data remain banned in both roles.
- **Rationale rewritten** in `README.md`, `SKILL.md`, `charter.md`,
  `tagging-and-cardinality.md`, `cost-model.md`: closed tags are about
  alert and dashboard stability, not series cost. The "user ID as a tag
  raises the bill 30% a month" example is removed. `cost-model.md` now
  states what Sentry bills (5 GB included, then $0.50/GB; Spike
  Protection does not cover metrics), with links.
- **SDK version.** Minimum is `sentry-sdk` 2.44.0 for metrics and
  2.64.0 for Conversations (was "`>=2.0`"). Tested version pinned:
  `sentry-sdk==2.75.0`.
- **`ai-agent-conversations.md` / `ai_agent_spans.py`:** doc links and
  product location updated (Explore → Agents → Conversations);
  deprecated token attributes replaced
  (`gen_ai.usage.cache_read.input_tokens`,
  `gen_ai.usage.reasoning.output_tokens`); unsourced "beta" label and
  cost formula removed; privacy and span-API notes added.

### Changed — behaviour of the Python reference (breaking)

- `MetricDef.latency` sends unit `"millisecond"` by default (was
  `"ms"`). Pass `unit="ms"` to keep an existing metric unchanged — the
  unit is part of a metric's identity.
- Sampling is uniform random per emission. The previous tag-hash scheme
  dropped whole tag combinations, and the documented "reweighting" never
  existed.
- Rate-limit drops are reported as one
  `instrumentation.rate_limit.drop_count` event per metric per window,
  not one `instrumentation.violation.count` event per drop. New
  `flush_rate_limit_drops()`.
- `instrumentation.violation.count`'s `rule` attribute is a fixed code,
  not the error message.
- `emit_counter` on a failure counter without `failure_class` now
  raises (documented before, not enforced).
- `init_sentry`: top-level `enable_logs=True`; `before_send_metric`
  kill switch (`DROPPED_METRIC_NAMES`); integrations imported lazily;
  the deprecated `send_default_pii` option is no longer passed.
- The approved bucket functions are pre-registered, so bucket-constrained
  metrics no longer fail validation out of the box.

### Changed — CI gate

- **M014 (new):** context attributes are declared and safe.
- **M007, M010, M011:** now implemented (they were documented but not
  coded). M010/M011 need `--baseline <registry file from main>`.
- **M012:** honours `loop_policy` (`"allowed"` passes; `"forbidden"`
  ignores the aggregator and the escape comment).
- Test files and the emission module's own forwarding calls are no
  longer flagged.
- No check ID retired or renumbered.

### Added

- `examples/python/conftest.py`, `requirements-dev.txt`,
  `test_ci_gate.py`. `pytest examples/python` now runs the reference
  gates against the real example code (they could not run before).

## [1.2.0] — 2026-06-19

First **tracing** surface. The skill, previously Metrics-only, now also
covers Sentry's AI Agents / Conversations product via the `gen_ai.*`
span conventions. No change to any existing metric API, the CI gate, or
the installer interface — this is purely additive.

### Added

- **`references/ai-agent-conversations.md`** — how to instrument AI
  agent conversations for Sentry's Explore → Conversations view:
  `gen_ai.conversation.id` (and `sentry_sdk.ai.set_conversation_id`),
  the three span types (`gen_ai.invoke_agent` / `gen_ai.chat` /
  `gen_ai.execute_tool`) with their required attributes, the
  `{role, parts}` message format, reasoning-part handling, token
  subset accounting (cached/reasoning are subsets, not separate
  totals), and how it composes with the governed metric helpers
  (failures still emit a `failure_counter`; the conversation id never
  becomes a metric tag). Sourced from the official Sentry docs.
- **`examples/python/ai_agent_spans.py`** — drop-in module:
  `set_conversation_id` (capability-gated against the beta
  `sentry_sdk.ai` API), `conversation_scope`, `{role, parts}` message
  helpers, and context managers for the three `gen_ai.*` span types
  with `set_chat_response` for the token/response side.

### Changed

- **`SKILL.md`** — description and intro now cover tracing alongside
  metrics; new decision rule 7 routes AI agent / LLM / tool / conversation
  work to the tracing reference; reference index and Python project-path
  table updated.
- **`references/charter.md`** — scope now includes AI agent conversation
  tracing; the general-tracing exclusion is narrowed to "everything
  except the `gen_ai.*` namespace."
- **`scripts/install.sh`** — `ai-agent-conversations.md` added to the
  concatenated rules file emitted for Cursor, Aider, Continue, and
  Windsurf.
- **`README.md`**, **`AGENTS.md`**, **`examples/python/README.md`** —
  updated to describe the metrics + tracing scope and list the new files.

## [1.1.0] — 2026-04-24

Progressive-disclosure refactor of `SKILL.md`. Hot-path bytes — the content
the agent reads on every skill invocation — shrink from 224 lines / 11.8 KB
to 69 lines / 5.6 KB (≈53% reduction) without removing any decision-driving
content. Deep rules stay in `references/` and load only when the task asks
for them. No behavior change for agents that follow the decision rules; no
change to the `MetricDef` schema, the Python examples, the CI gate, or the
installer command-line interface.

### Changed

- **`SKILL.md`** restructured as a lean dispatcher. Kept: YAML frontmatter
  with auto-invocation triggers, the six decision rules, language-detection
  hint, Python project-path table, and the reference index.
- **`scripts/install.sh`** `MINIMAL_CONCAT_FILES` expanded from 5 files to 7.
  `references/charter.md` and `references/review-rubric.md` are now inlined
  into the single rules file emitted for Cursor, Aider, Continue, and
  Windsurf, so agents that cannot lazy-load references still see the charter
  principles and the PR-review rubric. Claude Code continues to use the
  symlink install and benefits from the leaner `SKILL.md`.

### Removed (from `SKILL.md` only — no information lost)

- **Charter restatement** — the full version already lives in
  `references/charter.md`, linked from the reference index.
- **"When this skill applies" section** — duplicated the YAML
  `description:` field's auto-invocation triggers.
- **TypeScript and Go project-path tables** — placeholders for ports
  that have not shipped. Will be re-introduced alongside
  `examples/typescript/` (v0.2) and `examples/go/` (v0.3).
- **Quality-gate checklist** — the full version already lives in
  `references/review-rubric.md`, linked from the reference index.

### Rationale

Anything that loads on every skill invocation — every `SKILL.md` byte —
competes with the task itself for the model's attention and token budget.
The deleted sections were either duplicates of content the agent can
retrieve on demand, or placeholders for languages without shipped
references. Moving them out of the hot path shortens the preamble, lets the
model spend more attention on the actual coding task, and keeps the
progressive-disclosure boundary clean: `SKILL.md` decides *which* reference
to open; `references/` carries the depth.

## [1.0.0] — 2026-04-17

Stable release. Same content as 0.1.0; promoted to 1.0.0 to signal API
stability so downstream projects can pin the skill (`git checkout v1.0.0`
or `git submodule add -b v1.0.0 ...`) without expecting breaking changes
to SKILL.md, the reference docs, the Python example modules, the CI gate,
or the installer interface.

## [0.1.0] — 2026-04-17

Initial open-source release. Python canonical reference, production-tested at
Torta Studios.

### Added

- **SKILL.md** — language-aware skill contract with Anthropic frontmatter,
  auto-invocation triggers, decision rules, and quality-gate checklist.
- **12 reference docs** (`references/`): charter, signal-model, metric-classes,
  semantic-rules, naming-and-lifecycle, tagging-and-cardinality, cost-model,
  emission-boundaries, failure-taxonomy, surface-patterns, enforcement,
  review-rubric.
- **Python reference implementation** (`examples/python/`) — 11 drop-in
  modules: `metric_def.py`, `metric_tags.py`, `failure_taxonomy.py`,
  `emission_module.py`, `http_middleware.py`, `external_api_client.py`,
  `workflow_decorator.py`, `retry_loop.py`, `fallback_path.py`, `ci_gate.py`,
  `test_gates.py`.
- **Seven installation adapters** (`adapters/`): Claude Code, Claude.ai web,
  Cursor, Codex, Aider, Continue, Windsurf.
- **CI gate** with 13 AST-based checks enforcing metric identity, naming,
  tagging, lifecycle, cardinality, loop policy, and dynamic-name rules.
- **README.md** — value pitch, quick start, category overview, CI gate demo,
  gotchas, roadmap.
- **MIT LICENSE** — copyright 2026 Torta Studios.

### Notes

- Tested against `sentry-sdk>=2.0` (Python) as of April 2026. Sentry Metrics
  is still in open beta and has had pricing/API churn; pin an SDK version
  and watch Sentry's changelog.
- Python 3.11+ required for the reference examples (`StrEnum`, union type
  syntax).
