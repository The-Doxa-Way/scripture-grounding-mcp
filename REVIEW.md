# REVIEW.md — scripture-grounding-mcp review rules

Read by the `opus-reviewer` agent and `/code-review`, always from the BASE branch, so a PR that
edits this file does not change the rules for its own review. An edit to this file is a change to
a control. These rules came from the deleted CI review prompt (2026-12-06); the local review at the
push-review-gate tier is now the only review.

This repo is PUBLIC: an open-source MCP server that retrieves canonical Scripture text (YouVersion
Platform API, with the committed public-domain BSB corpus as a keyless fallback) for LLM grounding
and verification ("retrieve, don't recall": get_passage, verse_of_the_day, verify_quote,
verify_register).

## Failure modes

- **Secrets in a public repo.** No API key, token or credential anywhere: source, test fixtures,
  benchmark output, comments or examples. No secret value in a log line, error message or thrown
  exception. `.env*` stays out of git. A new config surface that reads a credential has no
  hard-coded fallback value.
- **Wrong verse labelled as canonical.** Reference parsing (verse ranges, chapter ranges,
  cross-chapter ranges, whole-book requests): an off-by-one or boundary error returns the wrong
  verse as canonical, the exact defect this server exists to prevent.
- **A verify_quote verdict that lies.** The verdict classes (exact / minor_variance / misquote /
  misattribution / different_translation / not_found) must not label a wrong quote as correct or a
  correct quote as wrong.
- **Score drift.** A change to normalization or diffing (`src/normalize.js`, `src/diff.js`) that
  can shift similarity scores or verdict thresholds is checked against the existing fixture and
  eval expectations, not only against its own new test.
- **A loosened register rule.** `verify_register`'s rule table (first-person language,
  companion/always-here claims, personhood claims): a loosened rule is a regression in the register
  guard, not a simplification.
- **MCP breaking changes.** A tool schema change in `src/index.js` (name, input or output shape,
  required fields) that is not additive breaks every client already wired to this server. Tool
  descriptions and parameter docs must still match behaviour.
- **Unvalidated input.** A user-supplied reference string is parsed defensively: malformed input
  returns a clear error or verdict, never an unhandled exception or a wrong passage. YouVersion
  responses are validated before use.
- **A test that cannot fail.** New or changed behaviour in `src/` has a test under `tests/` or
  `evals/`. `npm test` still passes, and no test is skipped or weakened to make a change green.

## Output

- Every finding names `file:line` and the evidence. Severity: HIGH (must fix), MEDIUM (should fix),
  LOW (nice to have).
- At most 3 style or naming nits. Correctness findings are never capped.
