---
name: "test-until-green"
description: "all tests pass"
---

# Test Until Green

**Category:** Testing  
**Slug:** `test-until-green`  
**Max Iterations:** 10

## Goal

All tests pass (`npm test` exits 0 with no failures or errors).

## Check Command

```bash
npm test
```

## Exit Condition

`npm test` exits 0 with zero failing tests.

## Steps

### Step 1 — Detect the test runner

Before running, confirm which test runner the project uses:

```bash
node -e "const p=require('./package.json'); console.log(JSON.stringify({test:p.scripts?.test, deps:Object.keys({...p.dependencies,...p.devDependencies}).filter(k=>/jest|vitest|mocha|jasmine|tap|ava/.test(k))}))"
```

Use the result to interpret output correctly in later steps.

### Step 2 — Run the full test suite

```bash
npm test 2>&1
```

If the command itself is missing (`npm test` returns "missing script: test"), stop and report: _"No test script found in package.json. Add a `test` script before running this loop."_

### Step 3 — Parse failures

From the output, extract:

- **Failing test names** (lines containing `FAIL`, `✗`, `×`, `not ok`, or assertion errors)
- **Error messages** (stack traces, assertion diffs)
- **Affected files** (file paths shown in the output)

If zero failures are reported and exit code is 0, the goal is already met — stop.

### Step 4 — Triage the first failure

Pick the **first** failing test only. Determine the failure type:

| Failure type | How to identify | Fix strategy |
|---|---|---|
| Assertion mismatch | Expected X, received Y | Fix the implementation or update the assertion if the behavior changed intentionally |
| Module not found | `Cannot find module` | Install the missing dep or fix the import path |
| Syntax / compile error | `SyntaxError`, `TSError` | Fix the syntax; run `npx tsc --noEmit` to get the full list |
| Timeout | `Timeout - Async callback was not invoked` | Fix the async logic; don't just raise the timeout |
| Snapshot mismatch | `Snapshot name:` | Only update snapshot if the UI/output change is intentional: `npm test -- -u` |
| Environment missing | Missing env var, DB not running | Add the env var or mock; document in README |

### Step 5 — Apply the minimal fix

Edit **only** the files needed to fix the root cause of the first failing test. Do not refactor surrounding code, do not fix multiple failing tests in one edit.

Rules:
- Change the production code **or** the test, not both in the same iteration unless the test expectation was genuinely wrong.
- If the fix requires a new dependency, install it: `npm install <pkg>` (add `--save-dev` if it is test-only).
- If a test was testing behavior that has intentionally changed, update the test and add a comment explaining the change.

### Step 6 — Re-run the check command

```bash
npm test 2>&1
```

- If exit 0 with no failures → **goal met, stop**.
- If the same test still fails → the fix was incomplete; re-read the error and try a different approach. Log what was tried in a comment.
- If a new test now fails → your fix introduced a regression; revert or narrow the change.
- Increment the iteration counter. If max iterations (10) reached without success, stop and summarize: list each failing test, what was attempted, and the recommended next manual step.

### Step 7 — Repeat

Return to Step 2 with the updated codebase.

## Guardrails

- **Never** delete a test to make the suite pass.
- **Never** use `--forceExit`, `--passWithNoTests`, or `--bail` flags to hide failures.
- **Never** add broad `try/catch` or empty catch blocks to silence errors.
- If a test has been failing for more than 3 consecutive iterations with different fixes, escalate: output the full error and stop.

## Recommended Agents

Claude Code, Cursor, Trae
