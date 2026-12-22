---
name: maintain-verification-skill
description: Check a project's verify skill and feature map against the current code and the running app, and correct what drifted. Use when a verify skill's steps stop working, after a round of screen changes, before a release, or when asked to audit the verify skill.
---

# Maintain a verification skill

*Adapted from `maintain-verification-skill` in [pstack](https://github.com/cursor/plugins/tree/main/pstack)
by Lauren Tan (MIT).*

Edit only the verification skill's own folder. Where the app no longer does what the map says, decide
which is wrong: a stale map is corrected, a broken app is reported.

## 1. Find it

Read the Verification skill row of `docs/agents/project.md`, or look for `verify-*` in the project's
`.agents/skills/` and `.claude/skills/`. With several, ask which. With none, stop and name
`create-verification-skill`.

## 2. Compare with the source

For each feature file, read the code behind it and list likely drift with file and line. Check that
the index matches its files. Search recent commits for a user-facing screen, endpoint or command the map lacks,
and cite the source path for each. Where there are many features, read them in parallel with
`codebase-explorer` agents; they return findings and drive nothing.

Done when every feature file has a source answer.

## 3. Drive every feature

Follow the skill's own launch. Run its doctor before the first journey and after any failure. Exercise
each feature at least once, even where the source looked unchanged. One that cannot be reached is
recorded with the route tried and what was missing.

Fix drift in the skill and drive that feature again. Leave product bugs for the report.

Done when every feature is driven, or recorded as unreachable, and everything started is stopped.

## Completion criterion

Report one outcome, with coverage by feature and any product bug found:

- **Clean:** nothing to change.
- **Changed:** the corrections, each driven after the edit.
- **Blocked:** what stopped the pass.
