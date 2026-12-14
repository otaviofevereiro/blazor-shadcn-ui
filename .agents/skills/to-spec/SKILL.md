---
name: to-spec
description: Turn agreed scope into a concise spec with testable acceptance and testing decisions. Save locally or publish only when authorized.
---

# To Spec

This skill takes the current conversation context and codebase understanding and produces a concise spec. Do not grill the user. Synthesize what is already known; ask only when a test seam is still load-bearing and unresolved.

Use the configured issue tracker when known. Otherwise save the spec under `.scratch/<initiative-slug>/spec.md`; do not ask merely to choose a tracker. Ask before publishing remotely if that action was not authorized.

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already. Use the project's domain glossary vocabulary throughout the spec, and respect any ADRs in the area you're touching.

2. Sketch the seams where the change will be tested. Prefer an existing seam to a new one. Use the highest seam that can see the behavior. Fewer seams are better; the ideal number is one.

If those seams are not already agreed in this conversation, ask the user to confirm them. If they are agreed, keep them.

3. Write the concise spec using the template below. Save it locally when no tracker is configured; publish remotely only when authorized and use the configured triage label.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Desired Outcome

State the desired user outcome in one or more testable statements. Add user stories only when they clarify distinct actors or behavior.

## Decisions

A concise list of decisions that affect behavior or implementation. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Acceptance and Testing

A concise list of acceptance and testing decisions. Include:

- A description of what makes a good test (only test external behavior, not implementation details)
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)
- Relevant tests per ticket; complete project suite during initiative QA
- If the product has a user-visible UI, an integration case for the new flow and a suite run during initiative QA

## Out of Scope

A description of the things that are out of scope for this spec.

</spec-template>
