---
name: fix
description: >
  Fix a bug-class issue: reproduce with a failing test, patch via tdd, keep the regression
  guard. If reproduction cannot be automated, document why then patch. Does not review,
  document, or commit unless the orchestrator authorizes a ticket commit.
---

# Fix

Fix the bug in the issue or report. Do not review or update initiative documentation. Commit only when the orchestrator explicitly authorizes a ticket commit; then stage only files changed for that ticket.

## Default path

1. Confirm bug-class and the reported failure (inputs, expected, actual).
2. Agree seams if not already agreed (`tdd`).
3. Write a **reproducing test** that fails on current behavior and matches the report (or an agreed narrowing).
4. Run it; confirm red.
5. Patch via `tdd` until green. Keep the test as the **regression guard**.
6. Before review: run the tests and static checks relevant to the ticket (`testing`). Red = defect; fix and re-run. Initiative QA runs the complete project suite once.

## Documented exception

If reproduction cannot be automated at an agreed seam: write why in the issue and/or commit message, then patch without a reproducing test. Still run relevant tests before review.

## Done

Return what changed, validation commands and results, commit reference if authorized, and unresolved risks.
