---
name: initiative-orchestration
description: Coordinate a multi-step feature, bug fix, or improvement from discovery through ticket implementation, independent review, initiative QA, and delivery. Use when work spans multiple concerns or needs durable execution state; skip for quick edits and standalone reviews.
---

# Initiative Orchestration

Own the outcome from discovery to verified delivery. Load only the skills and context needed for the current stage. Do not turn a small change into a planning exercise.

## Roles

- **Orchestrator:** the primary agent. Owns scope, decisions, dependencies, state, quality gates, and the final report.
- **Implementation worker:** executes one bounded ticket using `implement` or `fix` and relevant domain skills. Returns changed files, validation evidence, commit reference when authorized, and unresolved risks. Evaluates review findings on its ticket; does not approve its own work.
- **Independent reviewer:** reads the final ticket changeset, its requirements, and validation evidence in a separate agent context. Uses `code-review` and any risk-relevant review skill. Never edits the implementation or approves work it authored.

Use the host's native delegation mechanism when it is available. Keep the skills portable; do not assume agent file formats, model names, tools, or permissions. A single low-risk ticket may be implemented by the orchestrator when delegation costs more than it saves, but its final review must still be independent. If the host cannot provide an independent reviewer, leave the ticket blocked and report the limitation; do not call a self-review independent.

## Inputs and outputs

Use the authorized user objective, repository evidence, relevant existing specs/tests, and verified constraints as inputs. Produce only the artifacts the risk and execution scope need: decisions, actionable tickets, state when recovery is useful, validation evidence, reviewer outcomes, QA result, and a concise delivery report.

## Workflow

1. **Classify and scope.** Classify the work as `bug`, `feat`, or `improvement`. State the user outcome, constraints, and acceptance checks. Ask only when an unresolved choice could change behavior, scope, safety, or compatibility.
2. **Discover proportionally.**
   - Low risk: inspect the affected code, callers, and tests; proceed with a small change.
   - Medium risk: map affected modules and dependencies, compare viable approaches, and define ticket-level acceptance and validation.
   - High risk: also assess migration/rollback, security, performance, and operational risks; record decisions that will matter later.
   Load `research` only when current external facts are needed or requested. Use `grill-with-docs` for a load-bearing unresolved design choice, not as a mandatory interview. Use `codebase-design` when a module seam is undecided.
3. **Plan only as needed.** For authorized multi-step work, create one ticket per independently verifiable outcome; a one-outcome initiative may use one ticket. Split only when work has real blockers or distinct demoable outcomes; record true dependencies. Use the configured tracker, or `.scratch/<initiative-slug>/issues/` when no tracker is configured. Do not publish remotely without authorization.
4. **Persist recovery state.** For multi-ticket work, context handoffs, or work likely to span sessions, maintain `.scratch/<initiative-slug>/state.md` using [the execution record](references/execution-record.md). Update it after each transition. It is the recovery source of truth; chat history is not.
5. **Execute the frontier.** Work tickets only when their blockers are complete. Delegate bounded tickets to a reusable worker; parallelize only when files, resources, and dependencies are independent. Pass links to relevant artifacts rather than conversation history. Select only the skills needed for that ticket.
6. **Validate each ticket.** Use the ticket's acceptance checks and relevant tests, type checks, and static analysis before review. A bug fix needs a reproducing test or a documented reason it cannot be automated. Record the exact commands and results.
7. **Commit and review.** After ticket validation, create one focused commit when the execution mode authorizes commits; stage only that ticket's changes. Send the committed diff, requirements, and test evidence to an independent read-only reviewer. Record `APPROVED`, `APPROVED_WITH_NON_BLOCKING_FINDINGS`, or `CHANGES_REQUESTED`. Without an authorized commit, do not mark a ticket complete.
8. **Return findings to the worker.** If review raises any findings, send them back to the worker who implemented the ticket. For each finding, the worker either fixes it and returns validation evidence or declines it with a technical justification grounded in the ticket requirements, code, or tests. Record each disposition by finding ID. Commit corrections when authorized and send the corrected changeset or any disputed blockers back to the independent reviewer. A worker's decline cannot clear a blocker; if the reviewer still considers it blocking, keep the ticket open and escalate the unresolved decision to the orchestrator. Skip the worker handoff when there are no findings.
9. **Run initiative QA.** After all tickets are complete, verify cross-ticket integration and initiative acceptance. Reuse valid ticket evidence; run the complete relevant project suite once, not once per ticket. For visible flows, run the documented preview and UI suite when the environment supports it. A failure creates a remediation ticket and returns through implementation, validation, commit, and independent review before QA is repeated.
10. **Close with evidence.** Mark the initiative `COMPLETED` only when acceptance checks, required commits, reviews, and QA pass. Report delivered behavior, changed artifacts, test evidence, review/QA outcomes, and remaining limitations. Never claim token or cost savings without measurements.

## Model and cost choices

Use lower-cost host-supported models for routine classification, summaries, and bounded implementation; use stronger reasoning for architecture trade-offs, difficult debugging, and high-risk review. Do not hardcode a provider or model. Record invocation, model, token, and review-cycle data only when the host exposes it; do not add a telemetry system just to estimate savings.

## Safety

Preserve user changes. Do not stage unrelated files, overwrite user work, push, merge, or deploy without authorization. Follow repository branch and review protections. Report blockers explicitly instead of converting them into success-shaped completion.
