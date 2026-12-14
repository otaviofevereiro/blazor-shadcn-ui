# Initiative Execution Record

Create this file at `.scratch/<initiative-slug>/state.md` only for multi-ticket work, context handoffs, or initiatives likely to span sessions. Keep it current and concise.

```markdown
# <Initiative>

- Objective:
- Class: bug | feat | improvement
- State: DISCOVERY | PLANNING | READY | IMPLEMENTING | QA | COMPLETED | BLOCKED
- Acceptance:
- Decisions:
- Risks / blockers:
- Next action:

## Tickets

| ID | Outcome | Blocked by | State | Commit | Review | Validation |
|---|---|---|---|---|---|---|
| 01 | ... | None | TODO | — | — | — |

## Initiative QA

- State: NOT_STARTED | PASSED | FAILED | PASSED_WITH_ACCEPTED_RISKS
- Evidence:
- Remediation:

## Cost evidence (only when available)

- Agent invocations / models / tokens:
- Review cycles:
```

## State transitions

| Entity | Transition | Preconditions |
|---|---|---|
| Initiative | DISCOVERY → PLANNING | Objective, scope, and risk are understood |
| Initiative | PLANNING → READY | Acceptance checks and true dependencies are recorded |
| Initiative | READY → IMPLEMENTING | At least one unblocked ticket is ready |
| Initiative | IMPLEMENTING → QA | Every ticket is complete and has required validation, review, and commit evidence |
| Initiative | QA → IMPLEMENTING | QA failed and remediation tickets are recorded |
| Initiative | QA → COMPLETED | Initiative acceptance passes; no required remediation remains |
| Either | Any non-terminal state → BLOCKED | A named blocker prevents the next safe action |
| Either | BLOCKED → prior non-terminal state | The blocker is resolved and the recovery action is recorded |
| Ticket | TODO → IN_PROGRESS | All blockers are complete |
| Ticket | IN_PROGRESS → IMPLEMENTED | Change and ticket-level validation are complete |
| Ticket | IMPLEMENTED → REVIEW_PENDING | Final diff and evidence are ready; required focused commit exists |
| Ticket | REVIEW_PENDING → APPROVED | Reviewer returns an approval outcome with no blocking findings |
| Ticket | REVIEW_PENDING → CHANGES_REQUESTED | Reviewer identifies a blocking finding |
| Ticket | CHANGES_REQUESTED or APPROVED → IN_PROGRESS | The worker starts a correction in response to a review finding |
| Ticket | CHANGES_REQUESTED → REVIEW_PENDING | A disputed blocker and the worker's justification are sent to the independent reviewer |
| Ticket | APPROVED → COMPLETED | Approval covers the final changeset, all findings have a recorded worker disposition, and required evidence is recorded |
| Ticket | Any non-terminal state → BLOCKED | A named blocker prevents safe progress |

`BLOCKED` is not a completion state. Record the reason and the exact action or decision needed to resume. After interruption, read this file first, verify the recorded workspace and commits, then continue from `Next action`; do not infer completion from an old status.

Use `PASSED_WITH_ACCEPTED_RISKS` only for documented, explicitly accepted non-blocking risks. It never substitutes for an unmet acceptance check.

## Handoff

Send a worker or reviewer only:

- **Ticket and objective**
- **Allowed scope** and relevant files/artifact links
- **Acceptance checks** and agreed seams
- **Required skills** and validation commands
- **Expected return** (files, evidence, commit or review outcome, unresolved risks)

For review follow-ups, give the worker the review outcome and findings with their IDs. Record each response with the review evidence: `FIXED` with validation and correction commit when authorized, or `DECLINED` with justification. Send disputed blockers and corrected changesets back to the independent reviewer for a new outcome.

Do not forward full transcripts, unrelated tickets, or duplicate decisions already in the state file.
