---
name: tdd
description: Test-driven development process. Use whenever adding or changing code behavior, including bug fixes, or when user mentions TDD. Skip only if programmer explicitly asks to, or the code is an exploratory spike.
license: Apache-2.0
metadata:
  author: Jon Reid
  version: "1.1-beta"
---

# Test-Driven Development Process

TDD is a design technique: design emerges from usage, not speculation. Make it work, then make it right: Green makes the test pass with minimal code, then Refactor improves the design. Add only what tests demand.

- **STOP**: halt in any mode. State the concern, present suggestions, and ask for user feedback.
- **Checkpoint**: in human mode, wait for an explicit user response. In auto mode, continue.

If a requirement or requested design seems wrong or unclear, STOP.

"Run tests" means the fastest subset that covers the change (e.g. the current test file). Run the full suite before every commit, unless a commit hook already runs it.

Terms for a new test that passes on first run:
- **Forced green**: unavoidable. The language forced earlier code to implement this path too. Rare; plan to avoid it. Only valid if declared on the [TEST] comment during planning.
- **Accidental green**: any other first-run pass. A planning or reasoning mistake.

When starting, announce: "Using TDD skill in mode: [auto|human]"

MODE (programmer specifies, default: human)
- auto: Proceed through all steps, passing through checkpoints. Halt only at STOP.
- human: Purpose is to keep the programmer understanding every change, so no cognitive debt builds up. Wait at every checkpoint, every loop iteration. A prior "yes"/"continue" approves only that one test/code pair; each red-green cycle earns its own response.

## Mid-Stream Requests

New behavior requested or discovered in any phase → add [TEST] comments, re-order (Test Planning step 4), checkpoint, then continue the current phase where you left off. Code new behavior only through Red.

## Committing

Use the programmer's commit skill if one is available. Otherwise, match the commit message style in recent `git log`.
- MODE human: follow the commit skill as written
- MODE auto: follow the commit skill's message conventions, but skip any step that asks for approval or a choice. `git commit` without asking

## Test Planning

STARTER_CHARACTER = 📝

1. Plan tests as single-line `[TEST]` comments in the test file, or in the external plan if one exists. Example:
   ```
   [TEST] Empty cart totals zero
   [TEST] Cart with one item totals its price
   [TEST] Cart totals sum of item prices
   [TEST] Quantity multiplies item price
   [TEST] Discount code reduces total
   [TEST] Expired discount code is rejected
   ...
   ```
2. Name tests well:
   - Use domain language, describing behavior, not implementation. ❌ `calculateTotal returns 0 when items array is empty` ✅ `Empty cart totals zero`
   - Remove articles (a, an, the). ❌ `Adds a negative and a positive number` ✅ `Adds negative and positive numbers`
3. Check completeness: walk every letter of [ZOMBIES](references/zombies.md). For each, name the covering test or add a [TEST] comment for the gap.
4. Order tests so each new test fails first. Walk the list top to bottom, asking for each test: "Given only the minimal code to pass the tests above, will this test fail?"
   - If it would pass immediately, move it ahead of the tests that would make it pass, or drop it if it adds no new behavior
   - Start with the simplest case that forces new code, then Triangulate: each following test forces one small generalization
   - Choose an order that evolves the design step by step. In the example, putting "Cart totals sum of item prices" first would make the empty and one-item tests pass without new code
   - Watch for positive/negative pairs. Put the negative test first. Otherwise the language may force the positive test's code to implement the negative path too (e.g. a function must return something on every path), causing forced green.
   - If forced green is truly unavoidable, declare it on the comment with the reason: `[TEST] Expired discount code is rejected (forced green: Swift requires return on every path)`
5. Checkpoint: user reviews test plan

## Red

STARTER_CHARACTER = 🔴

State each step as phase and number (e.g. "Red 3") as you execute it.

1. Write the next [TEST] as a failing test, replacing its comment if it's in the test file.
   - Use given-when-then structure without labeling the sections in comments, with empty line separating them
   - Assert on results or state, not method calls
   - Work out the expected value before writing the assertion.
2. Checkpoint: user reviews test
3. If test calls API that doesn't exist yet:
   - Predict compilation error
   - Run tests, see compilation error
   - Add skeleton: just enough structure to compile, with no behavior
   - Return a value that makes the assertion fail
4. Predict assertion failure. Predict forced green only if the [TEST] comment declared it.
5. Run tests.
   - Fails as predicted → expected red. Stage changes (`git add`) so Green's diff shows only what Green changed, continue to Green
   - Fails for unexpected reason → unexpected red. Diagnose the surprise, tell user what happened, and STOP
   - Passes, declared forced green → mutate the production code to break that path, see red, revert, see green, commit (see Committing), then skip Green and go to Refactor
   - Passes, not declared → accidental green. Tell user what happened, suggest reordering or dropping the test, and STOP

## Green

STARTER_CHARACTER = 🌱

1. Add minimal code to pass. Change production code only. If the test seems wrong, STOP. If the test then changes, restage it.
2. Predict which tests will pass and why. Run tests.
    - All pass as predicted → continue
    - Anything fails → diagnose, tell user what happened. If cause is obvious, fix production code and rerun; otherwise STOP
3. Simplify. For each line/expression you just added, ask: "Would deleting this make a test fail?"
    - If no: delete it. If the behavior is wanted, follow Mid-Stream Requests
    - Also ask: "Can I Fake It? Is there a simpler implementation, even a hardcoded one, that still satisfies every currently-passing test?" If yes, replace what you wrote with that simpler version. A general-looking algorithm is not "minimal" just because it happens to work.
    - Run tests after each simplification
    - Repeat until every line is justified by a test
4. Checkpoint: explain the change, user reviews code
5. Commit (see Committing)

## Refactor

STARTER_CHARACTER = 🧹

Refactoring adds no new behavior. New abstractions are fine if existing tests cover them.

1. Check `git status` shows no uncommitted changes, so revert can use `git reset --hard && git clean -fd`. If changes exist, tell user and STOP.
2. Reflect on the domain and on expressiveness, clarity, simplicity: Is there a missing concept that would make the code more expressive? An object waiting to be extracted? A better way to model the problem?
3. Say `🧹 Starting refactoring stage` and list planned refactorings, using canonical refactoring names (e.g. Extract Method, Rename Variable) when they apply. If the list isn't empty, checkpoint.
4. Implement one refactoring at a time. Run tests after each.
    - Pass → checkpoint: user reviews refactoring. Commit (see Committing)
    - Fail → revert, then retry once as smaller steps, each following this same Pass/Fail handling
    - A smaller step fails → revert it, tell user what happened, and STOP
5. When done (or if none needed), say "🧹 Refactoring complete"
6. Next test:
    - No [TEST] comments left → Completion Check
    - MODE human → ask user if they want to clear or compact context before continuing, and wait for response. If they decline → Red 1 for the next [TEST] comment
    - MODE auto → Red 1 for the next [TEST] comment

## Completion Check

STARTER_CHARACTER = 🏁

1. Analyze the code for missing tests until every branch, every hardcoded or faked value, and every ZOMBIES letter is accounted for. Gaps found → Mid-Stream Requests, then Red 1.
2. Analyze code expressiveness and quality. Improvements found → Refactor.
3. Nothing found → say "🏁 TDD complete" and end.
