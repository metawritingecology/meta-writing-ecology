@AGENTS.md

# Claude Code Instructions

## Execution Checks

After resuming or compacting context, reread `AGENTS.md` and the current
task before making further edits. Acknowledging a rule ≠ following it.

Read the error before retrying. Retry only if the next attempt tests a
different explanation or there is evidence of a transient failure. If
the same failure persists, report the blocker and the last verified state.

Check the final diff and run the relevant checks against it. Report what
passed, failed, or was not run. An apology does not count as a rerun.

## Corpus Checks

Use owner-supplied replacement text for conceptual edits. Confirm the exact
approved target before altering concept entries or OSF-linked files.
For an approved move, check references to both the old and new paths.
