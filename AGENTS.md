<!-- ia -->
# Agent instructions

This catalog is host-agnostic. `AGENTS.md` is the process index; reusable procedures live in `.agents/skills/`.

## Working rules

- Search the repository for existing names, interfaces, and behavior. Check project docs for intended behavior and authoritative docs for unfamiliar APIs or configuration. Don't present unverified paths or symbols as existing.
- Ask when an unresolved choice materially affects behavior, scope, safety, or compatibility. Proceed with low-risk, reversible assumptions; state them when they matter.
- Stay within scope. Deliver working changes, not placeholder implementations. Change public contracts only when required; update affected tests and docs together.
- Lead with the answer or the decision needed.

## Initiative workflow

For multi-step features, fixes, and improvements, load `.agents/skills/initiative-orchestration/SKILL.md`. One Orchestrator owns scope, decisions, execution state, quality gates, and the delivery report. Use bounded Worker and separate read-only Reviewer contexts when the host supports delegation; skills define their procedures, not host-specific agent profiles.

Classify changes as `bug`, `feat`, or `improvement`. Keep quick edits and standalone reviews lightweight. Scale discovery, tickets, and persistent state to risk and complexity; ask only when a decision changes behavior, scope, safety, or compatibility.

- Use `fix` for bugs and `implement` for features or improvements. Apply only relevant domain skills.
- Validate each ticket against its acceptance checks before review. Blocking review findings prevent completion. Run initiative QA after all tickets are approved.
- For visible UI changes, load `frontend-design` before implementation. When a user-visible flow changes, load `ui-testing` to add an integration case; run the UI suite during initiative QA.
- Create tickets only for independently verifiable outcomes or real prerequisites. Use the configured issue tracker, or `.scratch/<initiative-slug>/issues/` when none is configured. Do not publish remotely without authorization.
- For multi-ticket work, context handoffs, or work spanning sessions, keep `.scratch/<initiative-slug>/state.md` current. See the orchestration skill's execution record.
- Commit only when the user or approved execution mode authorizes it. Each committed ticket must have a focused commit containing only that ticket's changes. Do not push, merge, or deploy without explicit authorization.

## Manual

| Skill | Use when |
|---|---|
| `improve-codebase-architecture` | The user asks for an architecture review or a deepening scan |
| `security-review` | The user asks for a security review, or orchestration selects it for a security-sensitive change |
| `performance` | The user names a performance cost, or acceptance/risk requires performance evidence |
| `apple-design` | The user asks for an HIG review or design feedback on a screen |

Design stops at seams, states, and a visual plan; it does not write product code. Usability review is read-only. Keep optional specialist review risk-based, not automatic for every change.

## Document

Update the matching document in the same task:

- Product or domain behavior → product or domain doc
- Stack, tests, CI, local run → engineering or setup doc
- Catalog skills → `.agents/skills/`, `catalog.json`, and `docs/rules.md`
- Product-specific agent constraints → product docs and product `AGENTS.md` outside any `<!-- ia -->` block
- Refresh a shipped-vs-planned status doc when its claims change
- Skip docs for comment-only, formatting, lockfile, or behavior-preserving refactors

## Bind

Read the skill files that bind. Do not apply a stack skill this repo does not have.

**When the product has this shape:**

- GitHub Actions workflows, a Dockerfile, a Compose file → `.agents/skills/github/SKILL.md`
- test projects in play, user-visible UI → `.agents/skills/testing/SKILL.md`
- Playwright is the UI harness → `.agents/skills/playwright/SKILL.md`
- layered Web / Application / Domain / Infrastructure → `.agents/skills/architecture/SKILL.md`
- user-visible running app → `.agents/skills/preview/SKILL.md`

**When these files are in play:**

- `*.cs` → `.agents/skills/csharp/SKILL.md`
- `*.razor` → `.agents/skills/blazor/SKILL.md`
- `*.yml` / `*.yaml` / `*.bicep` → `.agents/skills/azure-cicd/SKILL.md`

**When this task involves:**

- writing or rewriting prompts for LLM use → `.agents/skills/prompt-token-efficiency/SKILL.md`

Skills win on their topic. Do not contradict them here.

## Specify and slice

Do not create a spec or tickets for a trivial, single-outcome change. For material behavior or multi-ticket work, record concise requirements, decisions, acceptance checks, and true blockers in the configured tracker or local `.scratch/` artifacts. Use `to-spec` or `to-tickets` when requested or when their procedure is needed; do not ask for approval to restate scope already authorized by the user.
<!-- /ia -->

