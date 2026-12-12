# 5 · Review

**Goal:** catch defects, security holes, and needless complexity before the change merges — an
independent second opinion on correctness, quality, and risk.

## Use these

| Name | Kind | What it does | Reach for it when… | Install |
|------|------|--------------|--------------------|---------|
| `code-reviewer` | agent | Independent PR/diff reviewer; flags real issues with `file:line` | You want a diff reviewed and concrete issues surfaced | `metaphor agent install code-reviewer` |
| `code-patterns` | skill | Compare the diff against the `metaphor make` scaffold it started from and report every departure by severity | A change writes or edits Rust code of a shape `make` produces | `metaphor agent install code-patterns` |
| `security-auditor` | agent | OWASP-style diff audit, exploit-focused findings | You want the diff checked for exploitable weaknesses | `metaphor agent install security-auditor` |
| `perf-analyzer` | agent | Hot-path and allocation analysis, impact-ranked fixes | The change might regress performance | `metaphor agent install perf-analyzer` |
| `council` | skill | Multi-persona board that judges a unit's maturity/architecture/readiness and returns one least-downside call | You want a higher-altitude review than a diff — is this module/service/framework actually sound and ready? | `metaphor agent install council` |
| `council-chair` / `council-skeptic` / `council-steelman` | agents | The council's isolated dissenting seats: Chair synthesizes, Skeptic hunts the load-bearing assumption, Steelman builds the strongest case first | You're running `council` and want each seat reasoned independently | `metaphor agent install council-chair council-skeptic council-steelman` |

## Recommended flow

1. **Run the gate.** `metaphor lint check` runs clippy first — clear the
   automated findings before human-style review.
2. **Review the diff.** Use the `code-reviewer` agent or the built-in `/code-review` for an
   independent pass across correctness, readability, architecture, security, and performance.
3. **Audit security.** For anything touching auth, input, or sensitive data, run `security-auditor`
   (or the built-in `/security-review`) for an exploit-focused look.
4. **Cut complexity.** Apply the built-in `/simplify` to anything the review flags as needlessly
   complex; run `perf-analyzer` if the change could regress hot paths.
5. **Review at altitude.** When the question is bigger than a diff — is this module/service/framework
   mature, coherent, and ready? — run the `council` skill. It reads `metaphor.toml` to compose a
   roster fit for the repo type and returns one owned, least-downside recommendation plus the
   alternatives, not a both-sides summary.

## Hand-off

Reviewed and clean → move to [6 · Documentation](6-documentation.md), then
[7 · Deployment](7-deployment.md).
