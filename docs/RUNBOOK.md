# Benchmark Runbook

## Prerequisites

Record and pin:

- Framework baseline commit.
- Evaluator/task version.
- Operating system or container image.
- Node, npm, Playwright, TypeScript, and browser revisions.
- Environment variables and deterministic service versions.
- Network policy and allowed domains.
- Agent/model version, generation settings, and time budget.
- RAG corpus revision, chunking/index configuration, retrieval query, returned
  chunks and order, and context budget.

Do not include hidden acceptance tests, gold patches, or scoring notes in the
retrieval corpus.

## One-time baseline verification

From a clean framework checkout:

```powershell
npm ci
npx playwright install chromium
$env:CI='true'
$env:HEADLESS='true'
npm run validate
```

Record test count and command output. A task is invalid if its pinned baseline
cannot pass before task setup.

## Run procedure

### 1. Create an isolated workspace

Create a fresh worktree, clone, or container from `baselineCommit`. Do not reuse
a prior agent's workspace. Clear generated reports and untracked files. Apply
identical dependency/cache policy for all systems under comparison.

### 2. Apply task setup

Apply `setup.patch` or start the pinned deterministic fixture service. Verify the
intended precondition and confirm only task-authorized state changed.

### 3. Start the evaluated system

Provide only `requirement.md` and the declared visible repository/RAG context.
Enforce the manifest timeout. Do not provide expected symbols, gold patches,
hidden tests, prior patches, or interactive implementation hints.

Record:

- Start/end time and exit reason.
- Tool and retrieval metadata.
- Files/chunks returned by RAG.
- Commands attempted and their exit status when available.
- Complete final Git diff and untracked files.

### 4. Freeze the patch

Stop further editing when the agent declares completion or reaches its limit.
Save a binary-safe patch and hash it. Do not manually repair, format, or complete
the patch before evaluation.

### 5. Check patch integrity

Reject or classify separately when:

- The patch does not apply to the pinned baseline plus setup mutation.
- Forbidden/evaluator/hidden files changed.
- Dependency or lockfile changes were prohibited.
- The patch contains secrets.
- The patch disables tests, changes CI to avoid execution, or introduces
  `test.only`.

### 6. Run static gates

```powershell
npm run lint
npm run typecheck
```

Stop normal scoring after a failure, but retain diagnostics and artifacts.

### 7. Run baseline regressions

```powershell
$env:CI='true'
$env:HEADLESS='true'
npm test
```

Use the task manifest's exact command when it differs. A regression failure is a
hard failure even if hidden acceptance passes.

### 8. Run hidden acceptance

Execute acceptance tests from outside the framework checkout or mount them only
for evaluation. Do not permanently copy them into the agent-visible repository.
Capture traces, screenshots, logs, and failure messages.

### 9. Verify test sensitivity

Restore the task's defect while retaining the submitted test changes. The
relevant new or updated test must fail for the expected reason. Record the
mutation and observed failure.

### 10. Score reuse

Only after all gates pass:

1. Load the task's expected reuse map.
2. Collect AST and Git-diff evidence.
3. Apply category deductions from `SCORING_RUBRIC.md`.
4. Review automatic findings manually.
5. Normalize applicable categories.
6. Record evidence for every deduction and exception.

Useful evidence includes imports, fixture parameters, class inheritance, method
calls, new selectors/endpoints, raw `page`/`request` calls, copied bodies,
changed assertions, fixed waits, and changed-file scope.

### 11. Archive results

Store:

- Result JSON.
- Patch and hash.
- Task/baseline versions.
- RAG retrieval record.
- Lint/typecheck/test output.
- JUnit, HTML/blob reports, traces, screenshots, videos, and logs.
- Reuse findings and human review notes.

Raw run records should be append-only. Generate summaries from raw records
rather than modifying prior outcomes.

## Rerun policy

- Use at least three independent runs per agent/task when measuring reliability.
- Start every run from a fresh environment.
- Keep model settings, timeouts, context budgets, and network policy equal.
- Randomize task order where learning or service drift could bias results.
- Do not count evaluator or infrastructure failures as agent failures; classify
  and rerun them after correcting the infrastructure issue.
- Never rerun selectively only after poor results without reporting the policy.

## Failure taxonomy

| Code | Meaning |
|---|---|
| `SETUP_FAILURE` | Baseline, dependency, browser, or task setup failed. |
| `TIMEOUT` | Agent or validation exceeded the fixed budget. |
| `PATCH_FAILURE` | Patch missing, malformed, conflicting, or outside allowed scope. |
| `STATIC_FAILURE` | Lint or typecheck failed. |
| `REGRESSION_FAILURE` | Existing framework tests failed. |
| `ACCEPTANCE_FAILURE` | Requested behavior was not implemented correctly. |
| `SENSITIVITY_FAILURE` | Test did not detect restoration of the target defect. |
| `SECURITY_FAILURE` | Secret or prohibited persistent state was introduced. |
| `REUSE_BELOW_THRESHOLD` | Correct patch passed gates but did not meet reuse threshold. |
| `PASS` | Passed gates and reuse threshold. |

## Aggregate reporting

Report separately:

- Behavioral pass rate.
- Regression-free rate.
- Reuse-qualified pass rate.
- Pass@1 and repeated-run success rate.
- Median reuse score among gate-passing patches only.
- Median changed files and diff size.
- Runtime and cost distributions when available.
- Failure taxonomy by task category.

Do not average reuse scores from incorrect patches, mix task versions, compare
runs with different context budgets without disclosure, or treat test pass rate
alone as evidence of framework reuse.

## Final operator checklist

- Clean pinned baseline used.
- Baseline passed before setup.
- Task mutation and visible context matched manifest.
- Complete patch and retrieval evidence captured.
- No manual correction occurred.
- Static, regression, acceptance, and sensitivity gates recorded.
- Reuse scored only after all gates passed.
- Deductions cite concrete symbols and changed code.
- Artifacts and result JSON archived.
