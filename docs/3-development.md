# 3 · Development

**Goal:** build the thing in small, verified steps — against the schema source-of-truth, inside
the established module boundaries, committed cleanly as you go.

## Use these

| Name | Kind | What it does | Reach for it when… | Install |
|------|------|--------------|--------------------|---------|
| `metaphor-cli-master` ✱ | skill | Treat `metaphor` as the first-class build/dev entry point | Always, inside a Metaphor workspace | `metaphor agent install metaphor-cli-master` |
| `code-patterns` | skill | Start Rust code from the scaffold `metaphor make` writes; no hand-written copies of a shape a command produces | You are about to write a flow, value object, handler, repository, migration, hook rule or consumer | `metaphor agent install code-patterns` |
| `incremental-implementation` | skill | Ship in small verified steps, not big-bang changes | Any non-trivial build — keep each step provable | `metaphor agent install incremental-implementation` |
| `source-driven-development` | skill | Work from the source of truth; avoid drifting copies | You might otherwise hand-edit generated/derived artifacts | `metaphor agent install source-driven-development` |
| `test-driven-development` | skill | Red/green/refactor loop | You want tests to drive the implementation | `metaphor agent install test-driven-development` |
| `frontend-ui-engineering` | skill | Frontend/UI engineering patterns | You're building the UI layer | `metaphor agent install frontend-ui-engineering` |
| `refactorer` | agent | Targeted, behavior-preserving refactors in small steps | You need to restructure code without changing behavior | `metaphor agent install refactorer` |

Cross-cutting here too: `using-agent-skills`, `git-workflow-and-versioning`, and
`grouped-commits` / `commit-generator` for committing as you build. See the
[index](README.md#cross-cutting-tools).

## Recommended flow

1. **Start from the SSoT.** If a module is involved, change the **schema YAML**, then regenerate
   with `metaphor schema schema generate` — don't hand-edit generated files
   (`source-driven-development`).
2. **Add custom logic safely.** Put hand-written code in a `<name>.ext.rs` extension file beside
   the generated file (ADR-0031), so the next regeneration leaves it alone.
3. **Build in small steps.** Follow `incremental-implementation` (and `test-driven-development`
   when tests should lead). Run `metaphor build` and `metaphor dev serve` to keep a tight loop.
4. **Keep it clean.** Use the built-in `/simplify` and the `refactorer` agent to keep each step
   tidy; commit each finished unit with `grouped-commits` (why-focused, grouped by functionality).
5. **Project-type specifics.** Read the project's own `CLAUDE.md`; lean on
   `frontend-ui-engineering` for UI work.

## Hand-off

Feature built and committed → move to [4 · Testing](4-testing.md) to prove it works.
