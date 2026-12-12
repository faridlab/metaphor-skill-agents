# metaphor-skill-agents

Bundled Claude Code **skills** and **subagents**, installable into any project with one command.

Ships as a Metaphor CLI plugin (`metaphor agent ...`) or a standalone binary (`metaphor-agent ...`).

## Quick install

```bash
# 1. Install the plugin binary (downloads from GitHub releases → ~/.metaphor/bin/)
metaphor plugin add metaphor-agent@latest

# 2. Go into any project
cd /path/to/your-project

# 3. (optional) bootstrap .claude/ scaffolding
metaphor agent init

# 4. Install skills/agents
metaphor agent list                                      # browse what's available
metaphor agent install --all                             # everything (29 skills + 13 agents)
metaphor agent install --category generic                # only portable skills
metaphor agent install --category community              # the addyosmani/agent-skills set
metaphor agent install commit-generator code-reviewer    # pick specific ones

# Install into ~/.claude/ (available in every project, not just this one)
metaphor agent install --all --global
```

Also available: `metaphor agent info <name>`, `metaphor agent update`, `metaphor agent remove <name>`.
The `skill` alias works too: `metaphor agent skill commit-generator`.

## CLAUDE.md orientation (per project type)

Skills carry depth; `CLAUDE.md` carries orientation. Install per-project-type orientation files so Claude knows what kind of project it's inside on every turn — without loading heavyweight skills first:

```bash
# From the workspace root (repo with metaphor.yaml)
metaphor agent claude init         # writes root CLAUDE.md + one per project in metaphor.yaml
metaphor agent claude list         # see available templates
metaphor agent claude update       # force-reapply after template bumps
metaphor agent claude install type-module --path ./some-module   # single-file mode
```

Two workspace templates are auto-detected from `metaphor.yaml`:

- **workspace-framework** — the repo *builds* Metaphor (no `remote:` entries).
- **workspace-consumer** — the repo *uses* Metaphor (at least one `remote:` entry, pinned via `metaphor.lock`).

Five per-type templates match the `type:` field on each project:

| Type | Template purpose |
|------|------------------|
| `crate` | Rust library crate conventions |
| `backend-service` | Axum + SQLx + Tokio runnable server |
| `module` | DDD domain module; schema-YAML SSoT; hand code in `<name>.ext.rs` extension files |
| `cli-tool` | Subcommand dispatcher with plugin discovery |
| `mobileapp` | Kotlin Multiplatform + Compose + Koin + offline-first sync |

CLAUDE.md files live at the project root (not in `.claude/`). Idempotent: re-running `init` skips existing files unless you pass `--force` or use `claude update`.

## What's inside

> **Not sure which to use?** See the [lifecycle guide](docs/README.md) — it maps every skill and
> agent onto the stages of building software (ideation → design → development → testing → review →
> documentation → deployment → maintenance) so you can pick the right one for the goal in front of you.

- **29 skills** across three categories:
  - `metaphor/` (6) — Metaphor-workspace skills:
    - `metaphor-cli-master`: teaches Claude to treat the `metaphor` CLI as a first-class workspace tool (commands, plugin model, `metaphor.yaml`, when to prefer it over raw `cargo`/`npm`/`docker`).
    - `framework-handbook`: author the full "big framework" documentation set — philosophy, background, technology rationale, C4 architecture, maintainer guide, app-developer guide, contribution guide, glossary, ADRs — via a writer ↔ technical-manager review loop. Paired with the `technical-writer` agent.
    - `business-flow-bdd`: model each feature's business flow and turn it into executable BDD/Gherkin acceptance specs (Given/When/Then), wired to the project's test harness. Paired with the `business-flow` agent.
    - `council`: a context-aware, multi-persona architecture review board. Reads `metaphor.toml` to resolve the repo type (cli/framework/module/service/root) and auto-composes a roster of standing seats + context seats + invited guests, then synthesizes one least-downside recommendation. Paired with the `council-chair`, `council-skeptic`, and `council-steelman` agents.
    - `chaos-engineering`: runs the post-change chaos gate on a workspace dev stack — fault experiments proving steady state holds and recovery is clean, with the safety rules, verdict reading, the steady-state hook and the experiment shape.
    - `code-patterns`: start Rust code from the scaffold `metaphor make` writes (flow, value object, refusal, hook rule, ext, migration with RLS, consumer, and more), review the diff against it before merge, turn an owner correction into a template change, and name the commands in every agent brief.
  - `generic/` (5) — portable Backbone-adjacent skills: commit-generator, grouped-commits, cloud-infrastructure-architect, domain-specific-expert, orchestrate-agents
  - `community/` (18) — curated production engineering skills from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (MIT). Covers API design, TDD/spec-driven, debugging, CI/CD, planning, docs/ADRs, and more. Code review, simplification and security review are left to Claude Code's built-in `/code-review`, `/simplify` and `/security-review`. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- **13 subagents**: code-reviewer, test-writer, refactorer, doc-writer, perf-analyzer, security-auditor, debugger, onboarding-explainer, technical-writer, business-flow, council-chair, council-skeptic, council-steelman. Three of them (code-reviewer, security-auditor, test-writer) are merged versions combining the original drafts with structure from `addyosmani/agent-skills`. `technical-writer` (full framework handbook; complements the lighter `doc-writer`) and `business-flow` (document + BDD-test feature flows) drive the `framework-handbook` and `business-flow-bdd` skills respectively. The three `council-*` agents are the isolated dissenting seats (Chair synthesizes, Skeptic hunts the load-bearing assumption, Steelman builds the strongest case first) that drive the `council` skill.

All assets are embedded into the binary at compile time via `include_dir!`. Installation is a simple copy — no network, no registry.

## Install the plugin binary

```bash
cd metaphor-skill-agents
cargo build --release
# copy target/release/metaphor-agent into $PATH or ~/.metaphor/bin/
```

Once registered with `metaphor-cli`'s `KNOWN_PLUGINS`, it's invokable as:

```bash
metaphor agent list
metaphor agent install code-reviewer
```

## Usage

### From inside a project

```bash
# Bootstrap .claude/ scaffolding
metaphor agent init

# List what's bundled
metaphor agent list
metaphor agent list --category generic
metaphor agent list --installed

# Install into ./.claude/
metaphor agent install commit-generator
metaphor agent install code-reviewer test-writer
metaphor agent install --category generic
metaphor agent install --all
metaphor agent install existing-name --force

# Inspect an entry
metaphor agent info council

# Update
metaphor agent update                 # refresh everything installed
metaphor agent update commit-generator

# Uninstall
metaphor agent remove commit-generator
```

### Install globally (~/.claude/)

Add `--global` to any command:

```bash
metaphor agent install --all --global
metaphor agent list --global
```

### Natural alias: `metaphor agent skill <name>`

`skill` is an alias of `install` — the phrase the user asked for:

```bash
metaphor agent skill commit-generator
```

## Layout

```
metaphor-skill-agents/
├── Cargo.toml                       # metaphor-agent binary + metaphor_skill_agents lib
├── manifest.yaml                    # top-level catalog
├── src/
│   ├── main.rs                      # clap dispatcher
│   ├── lib.rs
│   ├── catalog.rs                   # include_dir asset scan + frontmatter parse
│   ├── target.rs                    # resolve project vs --global
│   └── commands/
│       ├── install.rs
│       ├── list.rs
│       ├── info.rs
│       ├── remove.rs
│       ├── update.rs
│       └── init.rs
└── assets/
    ├── skills/
    │   ├── generic/<name>/SKILL.md
    │   └── backbone/<name>/SKILL.md
    └── agents/<name>.md
```

## Adding your own skill / agent

1. Drop the skill directory into `assets/skills/<category>/<name>/` (must contain `SKILL.md` with YAML frontmatter: `name`, `description`).
2. Or drop an agent markdown into `assets/agents/<name>.md` (frontmatter: `name`, `description`, optional `tools`, `model`).
3. Append it to `manifest.yaml`.
4. `cargo build --release` — the `include_dir!` macro rebakes the assets.

## How install works

- Skills are directories: copied recursively into `<target>/.claude/skills/<name>/`.
- Agents are single files: copied to `<target>/.claude/agents/<name>.md`.
- Existing targets are preserved unless `--force` is passed.
- `update` is `install --force` over entries that are already present.
