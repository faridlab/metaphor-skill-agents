---
template: type-cli-tool
description: Rust command-line binary, often a metaphor plugin dispatched as a subprocess.
---

# Metaphor CLI Tool

A user-facing Rust binary. Its contract is arguments, stdout, stderr and the exit code; a metaphor
plugin is a separate binary found on `$PATH`, `$METAPHOR_PLUGIN_BIN_DIR` or `~/.metaphor/bin/`,
never a linked library.

## Rules

- Stdout carries data a script may read; logs, progress and errors go to stderr. Every failure
  exits non-zero with a message that says what to do.
- A plugin dispatched by `metaphor` accepts its leading namespace argument (`metaphor <ns> ...`) as
  well as direct invocation; check `src/main.rs` before adding a subcommand.
- A dry-run or preview path never writes files or calls the network; writing needs an explicit flag.
- No interactive prompt on a path CI may call.
- Keep `--help` and the README's command list in step with the code.
- Assets embedded with `include_dir!` are baked in at compile time: a changed asset reaches users
  only through a rebuilt and reinstalled binary.

<!-- rust-rules:start (full text: metaphora docs/handbook/rust-rules.md) -->
## Rust rules (NS01 to NS12)

Every Rust change follows NS01 to NS12 (types carry meaning, never panic on input, typed errors,
designed ownership, contained unsafe, pure core, structure, naming, reuse, dependencies, proof,
the CI gate). Full text: [`docs/handbook/rust-rules.md`](https://github.com/faridlab/metaphora/blob/main/docs/handbook/rust-rules.md)
in metaphora. Cite the code (for example `NS04`) in reviews and commits.
<!-- rust-rules:end -->
