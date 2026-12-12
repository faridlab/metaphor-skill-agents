# Changelog

All notable changes to `metaphor-skill-agents` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.1] - 2026-12-12

### Changed
- **`code-patterns` skill**: after a correction it now runs a loop. Fix the instance, record it in
  the metaphora handbook's pattern corrections log (or raise the **Seen** count of its row), and
  propose the template or check change with its test. A new pattern is added only for a shape
  written three times or a correction seen twice. A correction also covers a reviewer's note and a
  scaffold trial run that fails a gate. A repo's own scaffold (a package script such as
  `pnpm make:area`) is used exactly like `metaphor make`, so the skill applies outside Rust too.
  The pattern pages are described as live.

## [0.6.0] - 2026-12-12

### Added
- **`code-patterns` skill** (`metaphor/`): start Rust code in a Metaphor project from the scaffold
  `metaphor make` writes instead of a blank or copied file. It maps a task to its command (flow,
  value-object, refusal, hook-rule, ext, migration with `--rls`, consumer, aggregate and the rest),
  says to read and do the manual steps `make` prints, to fill in the flagged placeholders and keep
  every guard, to compare the diff with the pattern before merge and report each departure in
  severity buckets, to turn an owner correction into a template change with its conformance test,
  and to name the commands in every agent brief. It does not replace the repo's gates or the
  judgment rules. Catalog totals are now 29 skills and 13 subagents.

### Changed
- **`type-module`, `type-backend-service` and `workspace-consumer` templates** each gain a line
  pointing new hand-written code at `metaphor make`, the `code-patterns` skill and the handbook's
  pattern pages. Projects pick this up with `metaphor agent claude update`.

## [0.5.0] - 2026-12-05

### Removed
- **The nine `backbone/` skills** (`apps-maintainer`, `backbone-cli-master`,
  `backbone-schema-maintainer`, `crate-maintainer`, `creative-domain-architect`,
  `custom-logic-specialist`, `database-migration-specialist`, `framework-architect`,
  `modules-orchestrator`, about 500 KB). They described an earlier monorepo layout, a `backbone`
  CLI, a schema format the parser ignores and the `// <<< CUSTOM` zones that extension files
  replaced (ADR-0031); their helper scripts failed on current modules. The few rules that still
  hold (schema first, hand code in `.ext.rs`, business rules out of handlers, domain naming) now
  sit in the `type-module` CLAUDE.md template.
- **`code-review-and-quality`, `code-simplification` and `security-and-hardening`**: never used,
  and Claude Code ships `/code-review`, `/simplify` and `/security-review`. The
  `code-reviewer` and `security-auditor` agents stay.
- The `commit-generator` Rust analyzer and the `idea-refine` setup script: the analyzer matched a
  `libs/modules` layout that no longer exists, and the script pointed at a path skills are not
  installed under.

### Changed
- **`type-module` template** cut from 10.6 KB to about 2 KB of rules an agent cannot read off
  the code: regenerate with `metaphor schema schema generate`, hand code in extension files,
  released migrations are never edited, sibling dependencies need the allowlist, releasing is a
  version bump. Dropped the false claims (twelve CRUD endpoints, `metaphor make entity`,
  `src/module.rs`, `NNN_` migrations, no binary target, compile-time checked queries) and the
  graphify section; the Rust rules become a pointer to the handbook page.
- **`type-cli-tool` template** cut from 6.9 KB to about 1.6 KB: dropped the invented
  `pub fn run(Options)` layout, the folder tree and the `metaphor lint check` line; kept the
  stdout/stderr, dry-run, namespace-dispatch and embedded-asset rules.
- Both templates carry the Rust rules as a short marked pointer block to the handbook page.
- **`workspace-consumer` template** says module versions come from the service's `Cargo.lock`
  through `refs_from` (no `ref:` in `metaphor.yaml`) and that `modules/` is read-only, so sync
  fails rather than wipes.
- `type-crate`, `type-backend-service`, `type-mobileapp`, `workspace-framework`: pointers to the
  removed skills dropped; `metaphor lint check` described as clippy, SQLx no longer called
  compile-time checked.
- `framework-handbook` and `business-flow-bdd` teach extension files instead of CUSTOM markers.

Projects pick this up with `metaphor agent claude update` (templates) and
`metaphor agent update` (skills). Copies of the removed skills already installed in a
`.claude/skills/` folder stay until removed with `metaphor agent remove <name>`.

## [0.4.1] - 2026-10-17

### Changed
- **`apps-maintainer`** teaches pinned, maintained images: Valkey 9.0 instead of Redis 7
  (7.4+ is not open source), Mailpit instead of MailHog, Postgres 16, exact tags everywhere and
  digests in production, and never `:latest`. It also names the replacements for MinIO, Promtail
  and Node 20, which `metaphor doctor` now rejects. **`cloud-infrastructure-architect`** pins its
  example deployment to a release tag instead of `:latest`. Projects pick this up with
  `metaphor agent update apps-maintainer cloud-infrastructure-architect`.

## [0.4.0]

### Added
- **`chaos-engineering` skill** (`metaphor/`) — the post-change chaos gate as a first-class
  workflow: when the gate is mandatory vs exempt, the non-negotiable safety rules (dev stack
  only, never while someone else is using the stack, volumes untouchable), running the kit
  (`metaphor chaos` forwarder or `bash deployment/chaos/run.sh`; list → dry-run → targeted →
  live, `--full` legs), reading PASS/FAIL/SKIP verdicts and committing runlogs as evidence,
  wiring the product steady-state hook (`lib/steady-state.sh` — `flow_canary` / `tenancy_sweep`
  as thin wrappers over committed probe scripts), and the experiment shape for extending the
  catalog. Catalog totals are now 40 skills and 13 subagents (the README breakdown also catches
  up with `orchestrate-agents`).
- **`orchestrate-agents` skill** (`generic/`) — the multi-agent fleet pattern for large tasks: a
  project-manager agent runs first (priority order across tracks, a GO/NO-GO gate per track,
  guidance strings handed to the workers), the worker tracks then run as concurrent pipelines
  (spec→implementation chains, live verification legs, read-only recons — gated tracks are skipped
  by the script, not by judgment), and a steelman→skeptic→chair council closes the run against the
  workers' actual reports. The skill carries the construction rules (structured output schemas on
  every agent, gates as data, pipeline over barrier), the house-rules template every agent prompt
  must embed (read the repo's CLAUDE.md first; workers never commit, tag, or push — the
  orchestrator serializes review and keeps the user in the loop for anything outbound), and the
  orchestration discipline for the main conversation (background launch, no polling,
  journal inspection on suspicious results, never fabricating a pending agent's output). Catalog
  totals are now 38 skills and 13 subagents (docs already carried 38; the on-disk count catches up).

## [0.3.4]

### Changed
- **`grouped-commits` skill now requires self-contained, timeless messages.** Commit messages must
  decode on their own for a reader with no access to the planning context that produced them — no
  sprint/wave/pass labels, internal spec IDs, meeting references, or scorekeeping counts. The
  skill's description, message rules, and anti-patterns all carry the rule with good/bad examples,
  and the manifest summary reflects it. Rationale: messages are read years later by engineers and
  sessions that were not in the room; vocabulary defined only inside a planning document goes stale
  the moment that document's window closes.

## [0.3.3]

### Added
- **Ten council persona files** (`council/personas/`) — `dx-ergonomics`, `framework-author`,
  `api-extensibility`, `versioning-discipline`, `ddd-bounded-context`, `contract-seat`,
  `operational-realist`, `tester`, `ux`, and `devopssec`. These complete the persona registry: every
  context seat and conditional guest that `composition.yaml` wires for the `cli`, `framework`, `module`,
  and `service` repo types now ships as a file. Together with the `root`-context seats added in 0.3.2,
  the council now seats *every* roster from shipped persona files instead of regenerating any seat from
  the schema at run time. Each follows the genotype contract in `references/persona-schema.md`
  (lineage / lens / primary_attack / summon / engagement). Catalog totals are unchanged at 38 skills and
  13 subagents — these are seats within the existing `council` skill.

## [0.3.2]

### Added
- **Four council persona files** (`council/personas/`) — `systems-interaction`, `platform-engineer`,
  `strategist`, and the invited `domain-expert` seat. These materialize the `root`-context roster (and
  the `domain-expert` guest invited at the root/module/service levels) that `composition.yaml` already
  referenced, so the common "run the council at the metaphor root" path now seats from shipped persona
  files instead of regenerating them from the schema on every run. Each follows the genotype contract in
  `references/persona-schema.md` (lineage / lens / primary_attack / summon / engagement). Catalog totals
  are unchanged at 38 skills and 13 subagents — these are seats within the existing `council` skill.

## [0.3.0]

### Added
- **`council` skill** (`metaphor/`) — a context-aware, multi-persona architecture review board. Reads
  `metaphor.toml` to resolve the repo type (cli/framework/module/service/root) and scope, then
  auto-composes a roster (standing seats + context seats + conditionally invited guests) bounded to a
  single focus lens. Runs the dissenting seats as isolated subagents and ends with the Chair's one
  least-downside recommendation plus ranked alternatives — never a both-sides summary. Persists each
  run's report verbatim to `docs/council/<date>-<repo-type>-<unit>-<focus>.md` so the decision and the
  conditions it was made under survive the session. Ships the persona registry (`personas/*.yaml`), the
  roster rules (`composition.yaml`), the report contract and persona schema (`references/`), and a
  `metaphor.toml.example`.
- **`council-chair`, `council-skeptic`, `council-steelman` agents** — the council's isolated
  dissenting seats: the Chair synthesizes findings into one owned call, the Skeptic hunts the
  load-bearing assumption, the Steelman builds the strongest honest case before the critique. Derived
  from the persona registry (genotype → phenotype).

Catalog totals are now 38 skills and 13 subagents.

## [0.2.0]

### Added
- **`framework-handbook` skill** (`metaphor/`) — author the full "big framework" documentation
  set: philosophy, background, technology rationale, C4 architecture, maintainer guide,
  app-developer guide, contribution guide, glossary, and ADRs. Uses a writer ↔ technical-manager
  review loop with an explicit rubric, the Diátaxis lens, and Metaphor SSoT sourcing. Ships skeleton
  templates (`architecture.md`, `maintainer-guide.md`, `developer-guide.md`, `adr-NNNN.md`).
- **`technical-writer` agent** — drives the `framework-handbook` skill at handbook altitude;
  defers single-file README / API-reference / inline-comment work to `doc-writer`.
- **`business-flow-bdd` skill** (`metaphor/`) — model each feature's business flow (actors,
  preconditions, paths, business rules, postconditions) and turn it into executable BDD/Gherkin
  acceptance specs wired to the project's test harness. Ships `feature.feature` and cucumber-rs
  `steps.rs` templates.
- **`business-flow` agent** — drives the `business-flow-bdd` skill in author mode (document flows +
  scenarios) and test mode (wire step definitions and run them via `metaphor test`).
- **`grouped-commits` skill** (`generic/`) — commit changes split into focused commits grouped by
  functionality (small related files together, large files isolated), each with a one-line message
  that states *why* the change was made; no signatures, no context-free filler messages.
  Complements the *what*-focused `commit-generator`.

Catalog totals are now 37 skills and 10 subagents.

## [0.1.3]

### Changed
- Removed four `generic/` skills that duplicated community skills (code-review, ci-cd, shipping,
  security); their Backbone-specific guidance was preserved in the corresponding community skills
  (`code-review-and-quality`, `test-driven-development`) before removal.
- Removed the generic `tests-maintainer` skill (merged into community `test-driven-development`).
- Synced `Cargo.lock` with the version bump.

## [0.1.2]

### Added
- `agent claude` subcommand to install `CLAUDE.md` orientation files.
- `CLAUDE.md` templates for the workspace and each project type, registered in the manifest.
- Crate `CLAUDE.md` for Claude orientation.

## [0.1.1]

### Added
- `metaphor-cli-master` skill, registered in the manifest and README.

## [0.1.0]

### Added
- Initial release: bundled Claude Code skills and subagents installable into any project via
  `metaphor agent ...` or the standalone `metaphor-agent` binary. Assets embedded at compile time
  via `include_dir!`; `list` / `install` / `info` / `update` / `remove` / `init` commands.
