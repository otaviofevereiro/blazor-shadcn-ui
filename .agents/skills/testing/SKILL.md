---
name: testing
description: >
  Validate changed behavior with relevant tests per ticket, then run the full project suite
  once during initiative QA. A visible UI change also needs an integration case.
  Use when test projects are in play, or the product has a user-visible UI.
---

# Testing

**When:** test projects (`*Tests*`, `*UiTests*`) are in play, or the product has a user-visible UI.

- xUnit + FluentAssertions. NSubstitute for Application interfaces. `WebApplicationFactory` / Testcontainers for host and SQL. Playwright for UI integration. bUnit for Razor UX only — it does not replace a flow-level UI case.
- Domain: unit tests, no `DbContext`, no mocks of the type under test.
- Application: unit tests with fakes. Web/Infrastructure: integration tests, never against production.

```csharp
// BAD - "authz" only via bUnit visibility
cut.Find("article-body").Markup.Should().NotBeEmpty();

// GOOD - host test asserts the HTTP contract
response.StatusCode.Should().Be(HttpStatusCode.NotFound);
```

A change to authorization, search, or media without tests is incomplete.

Before ticket review, run the tests that exercise the changed behavior and the relevant static checks using the repository's documented tools. Focused runs during the red-green loop are fine. A red relevant test is a defect in this change; fix it and re-run. Record commands and results. If relevant tests cannot run here, say what could not run.

After every ticket is approved, initiative QA runs the complete project test suite once, including the UI suite when the product has one. Reuse valid ticket evidence; do not rerun an unchanged expensive suite without a reason.

If the product has a user-visible UI, a change to that UI is incomplete until a UI integration case covers the new or changed flow. Write that case in the ticket. Run the UI suite once during initiative QA, together with all project tests. If there is no UI test project, add one with Playwright (or the runner the repo already documents). Host HTTP tests still cover authorization and private bytes.

The procedure is the `ui-testing` skill. When Playwright is the harness, also follow `playwright`.
