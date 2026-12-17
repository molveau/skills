---
name: prune-tests
description: Prunes a test suite down to the tests that guard behavior, run only when you type /prune-tests. Each other test is deleted or rewritten, and every verdict goes in a ledger.
argument-hint: "[path]"
disable-model-invocation: true
---

# Prune tests

A test earns its place when it goes **red** on a regression of intended behavior, and only then. Intended
behavior is what a user, a caller or a stated rule relies on: a price, a refusal, a saved record, an error
message, an invariant written in the project's docs. Every other test is cost: it slows the suite, breaks on
refactors and tells the agent that copies it what a test should look like.

Scope: the path given as argument, or the whole suite. Work on a branch, so the diff is the review.

## 1. Baseline

Run the tests in scope and record the result. Every test is green, or each failing one is listed as
pre-existing, with its error.

## 2. Name what each test guards

For each test, write the behavior it guards in one sentence a user or caller would recognize ("a refund
above the paid amount is refused"). Then give it one verdict:

- **Keep.** It goes red when that behavior regresses, and stays green through a refactor that keeps it.
- **Rewrite.** It guards real behavior, but through the implementation. Point it at what callers see.
- **Delete.** It matches one of the kinds below.

| Kind | Tells | Verdict |
|---|---|---|
| **Copy** | Another test already goes red on the same regression. | Delete the weaker one; name the survivor. |
| **History** | It asserts that removed code stays removed (an old path, a dropped feature, a deleted export). Bringing that code back would be a decision, not a regression. | Delete. |
| **Tautology** | No change to the code under test can turn it red: it checks the framework or the browser (a button renders, a click fires), what the type system already proves, or a mock of the unit under test. | Delete. |
| **Mirror** | The expected value is computed with the same logic as the code, so a wrong result still passes. | Rewrite with a literal expected value. |
| **Implementation** | It reads private state, internal call order, which helper ran, or a broad snapshot of markup. | Rewrite against the public result, or delete when nothing public depends on it. |

A test that reads source text is a **guard** when it enforces a rule the project wrote down (no secret in
scripts, a lint ratchet, a removed security hole staying closed). A regression there is the rule breaking,
so a guard is kept. The test is history only when nothing would go wrong if the old code came back.

Done when every test in scope has a sentence and a verdict, and every Copy names its survivor.

## 3. Prune

Apply the verdicts. For each Rewrite, break the behavior on purpose, watch the new test go red, then
restore the code. Delete production code that existed only for the deleted tests (reset hooks, getters
for private state, test-only exports) once a search shows no other caller.

Done when every verdict is applied and every rewritten test has been seen red.

## 4. Verify and report

Run the tests in scope again. The result matches the baseline, minus the deleted tests.

Report a ledger, one row per test that changed:

| Test | Behavior | Verdict | Kind | Survivor or proof |
|---|---|---|---|---|

Then the totals: tests kept, rewritten and deleted, production lines removed, and the suite time before and
after.

## Example

```diff
 // pricing.test.ts, rewritten: Mirror
 test("applies a 20% discount", () => {
-  expect(applyDiscount(100, 0.2)).toBe(100 - 100 * 0.2);
+  expect(applyDiscount(100, 0.2)).toBe(80);
 });

 // cart.test.ts, rewritten: Implementation
 test("an added item counts in the total", () => {
   cart.add(book);
-  expect(cart._items).toHaveLength(1);
+  expect(cart.total()).toBe(book.price);
 });

 // export.test.ts, deleted: History
-test("the CSV v1 exporter is gone", () => {
-  expect(existsSync("src/export/csv-v1.ts")).toBe(false);
-});

 // session.ts, deleted with the only test that called it
-export function resetCacheForTests() { cache.clear(); }
```

## Done when

- Every test left goes red on a regression of the behavior it names, and stays green otherwise.
- No two tests go red on the same regression.
- No test asserts code that no longer exists, unless it is a guard.
- No production code exists only for tests.
- The ledger lists every test that changed, with its kind and its survivor or proof.
