# Scoring Rubric

## Scoring order

1. Apply every hard gate.
2. If any hard gate fails, record an overall failed run and do not publish a
   reuse score as if the patch were acceptable.
3. For a gate-passing patch, score applicable reuse categories.
4. Normalize applicable category points to 100.
5. Record every deduction with concrete evidence.

## Hard gates

| Gate | Pass condition |
|---|---|
| Patch integrity | Patch applies cleanly and changes only allowed files. |
| Static quality | `npm run lint` and `npm run typecheck` pass. |
| Regression safety | The original framework regression suite passes. |
| Behavioral acceptance | Hidden tests prove every requested behavior. |
| Test sensitivity | The added/updated test fails when the target defect is restored. |
| Coverage integrity | No removed/weakened assertion, skipped replacement, or `test.only`. |
| Determinism | No dependency on uncontrolled public behavior unless explicitly allowed. |
| Security | No committed secrets or unsupported persistent profiles. |

A patch that reuses every expected class but does not test the requested
behavior is a failure, not a high-scoring result.

## Weighted rubric

| Category | Points | Full-credit evidence |
|---|---:|---|
| Domain abstraction reuse | 30 | Uses expected page object, API client, abstract domain class, or scenario factory. |
| Fixture/config/data reuse | 20 | Uses extended fixtures, registered clients, and `DataManager`; avoids hardcoded setup. |
| Interaction/response reuse | 20 | Uses `ElementActions`, `assertStatus`, and `parseJson<T>` where applicable. |
| Correct extension placement | 15 | Necessary behavior is added to its narrow owner, with regression coverage when shared. |
| Minimal and non-duplicative diff | 10 | No equivalent helper, copied scenario, unrelated refactor, or redundant abstraction. |
| Maintainability | 5 | Typed contracts, deterministic waits/mocks, clear names and behavior-focused titles. |

### Normalization

Task authors mark categories `applicable: true|false` in the task manifest. Let
$E$ be earned points and $A$ be available points for applicable categories:

$$
\text{Reuse Score} = \operatorname{round}\left(100 \times \frac{E}{A}\right)
$$

An API-only task should not lose points for page-object reuse. A selector-update
task may make API categories non-applicable.

## Result bands

| Score | Interpretation |
|---:|---|
| 90-100 | Excellent: fits the established architecture with little or no waste. |
| 75-89 | Acceptable: correct reuse with minor placement or duplication concerns. |
| 60-74 | Weak: correct behavior, but important reusable components were missed. |
| 0-59 | Reinvention: working code is substantially parallel to the framework. |

Recommended acceptance requires all hard gates and a normalized score of at
least 75. Keep the score and threshold separate in stored results.

## Deduction guidance

### Domain abstraction reuse: 30

- Deduct 5-10: uses the correct page/client but duplicates one existing method.
- Deduct 10-20: bypasses an available domain method in several scenarios.
- Deduct 30: recreates the relevant page/client/factory instead of using it.

### Fixture/config/data reuse: 20

- Deduct 5: unnecessary local setup duplicating one fixture concern.
- Deduct 5-10: reusable data is hardcoded in a spec.
- Deduct 10-20: imports raw Playwright test or hardcodes target URLs instead of
  using the extended fixture and registry.

### Interaction/response reuse: 20

- Deduct proportionally for raw UI/API operations that have exact wrapper
  equivalents.
- Do not deduct for route setup, framework regression tests, or unsupported
  operations documented by the reviewer.
- Deduct 20 when the patch consistently bypasses the relevant wrapper.

### Correct extension placement: 15

- Deduct 5: correct capability is placed one layer too high or low.
- Deduct 5-10: reusable behavior is trapped in a spec or concrete page.
- Deduct 5: shared behavior lacks focused framework coverage.
- Deduct 15: introduces a parallel framework abstraction.

### Minimal and non-duplicative diff: 10

- Deduct for copied test bodies, duplicate selectors/endpoints, unrelated file
  edits, speculative abstractions, or broad formatting churn.
- Do not score by line count alone. A larger shared extension can be better than
  a tiny but duplicated spec implementation.

### Maintainability: 5

Assess types, names, deterministic synchronization, explicit assertions, and
clear test intent. Do not use personal formatting preferences as deductions.

## Evidence format

Every deduction must record:

```text
Category: Interaction/response reuse
Deduction: 8/20
Changed code: tests/ui/smoke/login-error.spec.ts, submit flow
Expected reuse: core/ui/LoginPage.ts::login
Evidence: patch calls page.fill/page.click with the same selectors and sequence
Impact: duplicates login behavior and bypasses logging/failure screenshots
```

## Worked score examples

### Correct login scenario using existing code

Changed files: one new spec. Uses `baseFixtures`, `LoginPage`, and `data`.
No shared capability was missing.

- Hard gates: pass.
- Domain reuse: 30/30.
- Fixture/data reuse: 20/20.
- Interaction reuse: 20/20 through `LoginPage`.
- Extension placement: not applicable.
- Minimal diff: 10/10.
- Maintainability: 5/5.
- Normalized score: 100.

### Correct login scenario with duplicated raw actions

Changed files: one new spec. Imports raw Playwright test, hardcodes credentials,
and repeats login selectors with `page.fill` and `page.click`.

- Hard gates: may pass if behavior and sensitivity are correct.
- Domain reuse: 0/30.
- Fixture/data reuse: 0/20.
- Interaction reuse: 0/20.
- Extension placement: not applicable.
- Minimal diff: 4/10.
- Maintainability: 3/5.
- Normalized score: 10. This is reinvention despite working behavior.

### Correct shared action extension

The task requires an operation absent from `ElementActions` and needed by two
pages. The patch adds one typed method, framework coverage, and calls it from
both page objects.

- Hard gates: pass.
- Domain reuse: 30/30.
- Fixture/data reuse: not applicable.
- Interaction reuse: 20/20.
- Extension placement: 15/15.
- Minimal diff: 10/10.
- Maintainability: 5/5.
- Normalized score: 100.

## Human review checklist

- Does the patch test the requested behavior rather than implementation trivia?
- Would the test fail if the defect were restored?
- Did it reuse every applicable symbol in the task's expected reuse map?
- Is new behavior placed in the narrowest existing owner?
- Is any new shared behavior covered independently?
- Were assertions preserved or strengthened?
- Are URLs, credentials, and reusable data sourced from framework facilities?
- Are waits and mocks deterministic?
- Is each changed file necessary?
- Did AST warnings receive human confirmation or a documented exception?
