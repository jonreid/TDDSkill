---
name: tdd
description: Test-driven development process. Use whenever adding or changing code behavior, including bug fixes, or when user mentions TDD, test-first, or red-green-refactor. Skip only if programmer explicitly asks to, or the code is an exploratory spike.
license: Apache-2.0
metadata:
  author: Jon Reid
  version: "1.0"
---

# Test-Driven Development Process

TDD is a design technique: design emerges from usage, not speculation. Make it work, then make it right: Green makes the test pass with minimal code, then Refactor improves the design. Don't design ahead of the tests; only add what tests demand.

If a requirement or requested design seems wrong or unclear, STOP (even in auto mode). Whenever you STOP, state the concern, present suggestions, and ask for user feedback.

"Run tests" means the fastest subset that covers the change (e.g. the current test file). Run the full suite before every commit.

Terms for a new test that passes on first run:
- **Forced green**: unavoidable. The language forced earlier code to implement this path too. Rare; plan to avoid it. Only valid if declared on the [TEST] comment during planning.
- **Accidental green**: any other first-run pass. A planning or reasoning mistake.

When starting, announce: "Using TDD skill in mode: [auto|human]"

MODE (programmer specifies, default: human)
- auto: DO NOT ask for confirmation or approval. Proceed through all steps without stopping, except where a step says STOP even in auto mode.
- human: Purpose is to keep the programmer understanding every change, so no cognitive debt builds up. STOP AND WAIT for an explicit user response at every step marked "If MODE is human", every single loop iteration. A prior "yes"/"continue" only approves that one test/code pair — it does not carry forward to the next test in the list. Never chain multiple red-green cycles into one turn without a human response in between.

## Mid-Stream Requests

New behavior requested or discovered in any phase → add [TEST] comments, re-order (Test Planning step 5), wait for confirmation if MODE is human, then continue the current phase where you left off. Never code directly.

## Committing

Use the programmer's commit skill if one is available. Otherwise, match the commit message style in recent `git log`.
- MODE human: follow the commit skill as written
- MODE auto: follow the commit skill's message conventions, but skip any step that asks for approval or a choice. `git commit` without asking

## Test Planning

STARTER_CHARACTER = 📝

1. Think about what the code you want to write should do
2. Plan tests as single-line `[TEST]` comments in the test file, or in the external plan if one exists. Example:
   ```
   [TEST] Empty cart totals zero
   [TEST] Cart with one item totals its price
   [TEST] Cart totals sum of item prices
   [TEST] Quantity multiplies item price
   [TEST] Discount code reduces total
   [TEST] Expired discount code is rejected
   ...
   ```
3. Name tests well:
   - Use domain language, describing behavior, not implementation. ❌ `calculateTotal returns 0 when items array is empty` ✅ `Empty cart totals zero`
   - Remove articles (a, an, the). ❌ `Adds a negative and a positive number` ✅ `Adds negative and positive numbers`
4. Check completeness - walk through [ZOMBIES](references/zombies.md) explicitly:
   - Zero/empty cases covered?
   - One item cases covered?
   - Many items cases covered?
   - Boundary transitions covered?
   - Interface clarity verified?
   - Exceptions/errors covered?
5. Order tests so each new test fails first. Walk the list top to bottom, asking for each test: "Given only the minimal code to pass the tests above, will this test fail?"
   - If it would pass immediately, move it ahead of the tests that would make it pass, or drop it if it adds no new behavior
   - Start with the simplest case that forces new code; each following test should force one small generalization
   - Choose an order that evolves the design step by step. In the example, putting "Cart totals sum of item prices" first would make the empty and one-item tests pass without new code
   - Watch for positive/negative pairs. Put the negative test first. Otherwise the language may force the positive test's code to implement the negative path too (e.g. a function must return something on every path), causing forced green.
   - If forced green is truly unavoidable, declare it on the comment with the reason: `[TEST] Expired discount code is rejected (forced green: Swift requires return on every path)`
6. If MODE is human, wait for confirmation after test planning

## Red

STARTER_CHARACTER = 🔴

State each step as phase and number (e.g. "Red 3") as you execute it.

1. Write the next [TEST] as a failing test, replacing its comment if it's in the test file. No intermediate markers.
   - Use given-when-then structure without labeling the sections in comments, with empty line separating them
   - Assert on results or state, not method calls
   - Work out the expected value before writing the assertion.
2. If MODE is human, ask user to review test
3. If test calls API that doesn't exist yet:
   - Predict compilation error
   - Run tests, see compilation error
   - Add skeleton: just enough structure to compile, with no behavior
   - Return a value that makes the assertion fail
4. Predict assertion failure. Predict forced green only if the [TEST] comment declared it.
5. Run tests.
   - Fails as predicted → expected red. Stage changes (`git add`) so Green's diff shows only what Green changed, continue to Green
   - Fails for unexpected reason → unexpected red. Diagnose the surprise, tell user what happened, and STOP (even in auto mode)
   - Passes, declared forced green → mutate the production code to break that path, see red, revert, see green, commit (see Committing), then skip Green and go to Refactor
   - Passes, not declared → accidental green. Tell user what happened, suggest reordering or dropping the test, and STOP (even in auto mode)

## Green

STARTER_CHARACTER = 🌱

1. Add minimal code to pass. Change production code only. If the test seems wrong, STOP (even in auto mode). If the test then changes, restage it.
2. Predict which tests will pass and why. Run tests.
    - All pass as predicted → continue
    - Anything fails → diagnose, tell user what happened. If cause is obvious, fix production code and rerun; otherwise STOP (even in auto mode)
3. Simplify. For each line/expression you just added, ask: "Would deleting this make a test fail?"
    - If no: delete it. If the behavior is wanted, follow Mid-Stream Requests
    - Also ask: "Is there a simpler implementation — even a hardcoded/faked one — that still satisfies every currently-passing test?" If yes, replace what you wrote with that simpler version. A general-looking algorithm is not "minimal" just because it happens to work.
    - Run tests after each simplification
    - Repeat until every line is justified by a test
4. If MODE is human, explain the change, then ask user to review code
5. After user approves (MODE human) or immediately (MODE auto), commit (see Committing)

## Refactor

STARTER_CHARACTER = 🧹

Refactoring adds no new behavior. New abstractions are fine if existing tests cover them.

1. Check `git status` shows no uncommitted changes, so revert can use `git reset --hard && git clean -fd`. If changes exist, tell user and STOP (even in auto mode).
2. Reflect on the domain: Is there a missing concept that would make the code more expressive? An object waiting to be extracted? A better way to model the problem?
3. Think about improvements to expressiveness, clarity, simplicity
4. Say `🧹 Starting refactoring stage` and list planned refactorings, using canonical refactoring names (e.g. Extract Method, Rename Variable) when they apply. If MODE is human and the list isn't empty, wait for confirmation.
5. Implement one refactoring at a time. Run tests after each.
    - Pass → if MODE is human, ask user to review refactoring. After user approves (MODE human) or immediately (MODE auto), commit (see Committing)
    - Fail → revert, then retry once as smaller steps, each following this same Pass/Fail handling
    - A smaller step fails → revert it, tell user what happened, and STOP (even in auto mode)
6. When done (or if none needed), say "🧹 Refactoring complete"
7. Next test:
    - No [TEST] comments left → Completion Check
    - MODE human → ask user if they want to clear or compact context before continuing, then STOP. If they decline → Red 1 for the next [TEST] comment
    - MODE auto → Red 1 for the next [TEST] comment

## Completion Check

STARTER_CHARACTER = 🏁

1. Analyze the code for missing tests, including anything still hardcoded or faked. Gaps found → add [TEST] comments, re-order (Test Planning step 5), wait for confirmation if MODE is human, then Red 1.
2. Analyze code expressiveness and quality. Improvements found → Refactor.
3. Nothing found → say "🏁 TDD complete" and STOP.
