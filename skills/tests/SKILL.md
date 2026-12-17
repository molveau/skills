---
name: tests
description: Tests that guard intended behavior, one per behavior, each seen red. Use when writing or reviewing a test, at the red step of TDD, when a plan lists the tests of a task, or when briefing a subagent that will write tests.
---

# Tests

A test earns its place when it goes **red** on a regression of intended behavior, and only then. Intended
behavior is what a user, a caller or a stated rule relies on: a price, a refusal, a saved record, an error
message, an invariant written in the project's docs. A test that fails for any other reason costs CI time,
breaks on refactors, and teaches the next agent that copies it the wrong shape.

TDD decides when a test is written: before the code. This skill decides which test, and whether one is
needed at all.

## Before writing a test

1. **Name the behavior** in one sentence a user or caller would recognize, and use it as the test name
   ("a refund above the paid amount is refused"). A change with no behavior of its own (a refactor, a
   rename, styling, copy, config) gets no new test: the existing suite staying green is its check, and
   visuals are judged by a person.
2. **Search the suite** for a test that already goes red when that behavior breaks. When one exists, extend
   it with the new case, or rely on it as is.
3. **Test through the public surface**, at the lowest level that sees the behavior: a pure function through
   its return value, a route through request and response, a component through what the user reads and
   does (roles, labels, text). Varying inputs of one behavior go in one table-driven test.
4. **Write literal expected values.** Replace only the boundaries the project does not own (network, clock,
   payment provider, email) with fakes; the unit under test always runs for real.
5. **See it red for the right reason**: the assertion fails because the behavior is missing, not because of
   an import error or a typo. Then make it green.

## Tests that do not earn a place

| Kind | Tells | What to do |
|---|---|---|
| **Copy** | Another test already goes red on the same regression. | Keep one; the stronger one. |
| **History** | It asserts that removed code stays removed (an old path, a dropped feature, a deleted export). Bringing that code back would be a decision, not a regression. | Delete. |
| **Tautology** | No change to the code under test can turn it red: it checks the framework or the browser (a button renders, a click fires), what the type system already proves, or a mock of the unit under test. | Delete. |
| **Mirror** | The expected value is computed with the same logic as the code, so a wrong result still passes. | Use a literal expected value. |
| **Implementation** | It reads private state, internal call order, which helper ran, or a broad snapshot of markup. | Assert the public result, or delete it when nothing public depends on it. |

A test that reads source text is a **guard** when it enforces a rule the project wrote down (no secret in
scripts, a lint ratchet, a removed security hole staying closed). A regression there is the rule breaking,
so a guard earns its place. Production code exists for users and callers; a reset hook, a getter for
private state or an export added only for a test goes with that test.

## With subagents

Subagents write tests per task, so copies pile up across tasks.

- A plan lists, per task, the behaviors to guard (one sentence each) and the existing tests that already
  cover the area. A task with no new behavior lists none.
- The brief to an implementer carries those sentences and test paths, and names this skill.
- The reviewer checks every new test against the table above and against the existing suite, and reports
  each Copy with its survivor.

## Done when

- Every new test is named after one behavior and was seen red for that behavior.
- No new test matches a kind in the table, guards excepted.
- No existing test already went red on a behavior a new test claims.
- No production code was added only for a test.
