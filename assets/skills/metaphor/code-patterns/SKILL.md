---
name: code-patterns
description: Start Rust code in a Metaphor project from the scaffold `metaphor make` writes, and review it against that scaffold before merge. Load it whenever you are about to write or change Rust code for a new entity, aggregate, value object, flow, handler, repository, service, event, command, query, migration, hook rule, refusal or event consumer, when reviewing such a change before it merges, when briefing a subagent to write such code, and when the owner corrects how code was written.
---

# Code patterns: start from the scaffold, end against it

`metaphor make` writes the standard shapes (the house rules already built in, tests beside them).
A scaffold cannot be remembered wrong; a hand-written copy of one can. Start from the command, not
from a blank file and not from a nearby file that may predate the rules.

Pattern pages, one per command, with the code and its wrong twin:
<https://github.com/faridlab/metaphora/tree/main/docs/handbook/patterns> (they appear when the
`metaphor make patterns` generator lands; if the folder is missing, `metaphor make <command> --help`
and the plugin's `docs/commands-make.md` are the reference). If the repo has its own code rules
page, read it too: it wins over this skill.

## 1. Before writing

1. Match the task to a command. Run it **from the crate root** (the directory whose `Cargo.toml`
   holds the `[package]`); `--module` is only for the old `libs/modules/<name>` layout.

   | Task shape | Command |
   |---|---|
   | A feature the schema cannot generate (port, adapter, service, handler) | `metaphor make flow <name> --entity <Entity> --verb <snake_verb>` |
   | A validated value parsed once at the edge | `metaphor make value-object <Name>` |
   | Why a call is turned down, with stable error codes | `metaphor make refusal <name>` |
   | A write-path rule in `schema/hooks` | `metaphor make hook-rule <file_stem> --id <R0000> --name <a_snake_sentence> --error-code <code> [--entity E] [--when create\|update\|delete\|read]` |
   | Hand code beside a generated file | `metaphor make ext <path/to/generated.rs>` (`--declarations` for `src/lib.rs`) |
   | A table, optionally fenced by row-level security | `metaphor make migration <name> --create <table> [--rls org\|company\|actor]` (`--table <t>` to alter) |
   | A consumer of an outbox event, safe to redeliver | `metaphor make event <Past> --entity <E>`, then `metaphor make consumer <name> --event <Past>` |
   | An aggregate root (handed the id and the time) | `metaphor make aggregate <Name>` |
   | A repository port and its Postgres adapter | `metaphor make repository <Entity>` |
   | A single HTTP handler | `metaphor make handler <name> [--crud]` |
   | A pure domain service (a decision from facts passed in) | `metaphor make service <Name>` |
   | A domain event | `metaphor make event <PastTense> --entity <E>` |
   | A CQRS command / query | `metaphor make command <Name> --entity <E>` / `metaphor make query <Name> --entity <E>` |
   | A named, testable business rule | `metaphor make spec <Name>` |
   | A new entity | Not a scaffold: write `schema/models/<entity>.model.yaml`, then `metaphor schema generate` |

   Run `metaphor make <command> --help` for flags your installed version has; this table can be
   older than the plugin.
2. Never hand-write a shape a command produces. If no command fits, open the matching pattern page
   and copy its shape (and avoid its wrong twin). If neither exists, say so in the review: it is a
   candidate for a new pattern (section 4).
3. `make` never overwrites: if it refuses, read which files are in the way instead of forcing it.
4. Read what `make` printed, then do each manual step it names. Typical ones: mount the routes
   (it prints the line; it edits no router), grant the permissions the guards name, regenerate
   `migrations.manifest` with the repo's script, run `metaphor schema generate` after `make ext`,
   re-run the RLS role grant script after a fenced migration, wire the consumer into the relay's
   publish closure. A scaffold with its manual steps undone is not finished.

## 2. Fill in the template

- Replace every placeholder the scaffold flags: the example rule and fields, the SQL columns, and in
  a hook rule the `assert` sentence, the `enforced_by` pointer (`file.rs::function`) and the
  `justification`. A rule whose `enforced_by` names nothing counts as not enforced.
- Keep every guard. Routes stay wrapped in the guard helper and fail closed. Never write
  `// unguarded: <why>` unless the owner gave that reason. Keep the org/company fence helpers in
  repositories; never query the pool directly.
- Keep the error shape and stable codes. Add a refusal variant and a code per rule; do not return
  `anyhow` or a bare string from domain or application code.
- Keep the clock and ids passed in from the edge; keep tests in the sibling `*_tests.rs` file (never
  an inline `mod tests`), named by what they prove. Replace the placeholder tests with ones for the
  real rule.
- Hand code goes in `.ext.rs` or a file listed under `user_owned:`, never inside a generated file.

## 3. Before merging

Compare the diff with the patterns it used. For every departure (a guard removed, a different error
shape, a query outside the fence, a test inline, a rule without a ledger entry), report it in the
owner's review format: severity buckets (Must fix, Should fix, Non-blocking, Nit), stable IDs
(`F1`, `F2`), a `file:line` link verified on the branch, and the rule it breaks (NS code or ADR)
plus the pattern page. Say "verified clean" for what matched, so silence is not read as unchecked.
A departure is allowed only when the owner agrees; then record why next to the code.

Run the cheap per-change checks the repo's own `CLAUDE.md` names (format, lint, the tests of the
changed code and of its direct users), as that file says.

## 4. After a correction from the owner

Fixing this instance is half the job. Ask what template or pattern would have prevented it, and
propose that change: edit the template in `metaphor-plugin-codegen` together with its conformance
test (`tests/template_conformance.rs`), then regenerate the pattern pages. Add a new pattern only
for a shape written three times or a correction that keeps coming back. Do not edit a template as a
side effect of unrelated work; propose it and let the owner decide.

## 5. In every agent brief

Name the `make` commands and pattern pages the agent must start from, and the departures to report
back. Without that, a subagent starts from a blank file.

## What this skill does not replace

- The repo's gates still run: the Rust gate (fmt, clippy, tests, deny), the schema guard,
  `metaphor schema doctor` and `undeclared`, the rule baselines.
- Judgment rules no template decides still need a reviewer: an abstraction with a single caller,
  how big an aggregate is, where a context boundary falls, whether a rule belongs in the schema
  hooks or in code.
