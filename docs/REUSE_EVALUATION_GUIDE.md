# Reuse-Centered Evaluation Guide

## Purpose

This benchmark evaluates whether a code-generating agent can work as a
maintainer of an established Playwright QA framework. Generating an independent
working test is insufficient. The patch must understand the repository,
preserve its contracts, and reuse existing behavior wherever that behavior
already exists.

The benchmark answers four separate questions:

1. Did the patch implement and test the requested behavior?
2. Did it preserve the existing regression suite?
3. Did it discover and reuse the relevant framework components?
4. Is any necessary new code placed where future tests can reuse it?

Correctness and regression safety are hard gates. Reuse and maintainability are
scored only after those gates pass.

## Non-goals

This benchmark does not reward:

- Maximum lines of new code.
- A passing test that duplicates existing flows.
- Mechanical conformance that does not test the requested behavior.
- Changes to the framework solely to make scoring easier.
- Agent-specific rules embedded in the legacy framework.
- Autonomous repair loops, production credentials, or public-site reliability.

New code is not inherently wrong. Unnecessary new code is the target of the
reuse evaluation.

## SME English test case input

The primary agent input may be the complete manual test case written in plain
English by a subject matter expert (SME). The SME describes what to test, while
the agent is responsible for discovering how the existing repository automates
that behavior.

The English test case should contain:

- A clear test name and business purpose.
- Preconditions and required application state.
- Test data described by business meaning, such as "the configured default
  user," rather than hardcoded secrets.
- Ordered user or API steps.
- Expected results, including intermediate outcomes when they matter.
- Relevant variants or negative cases.
- Product constraints, such as the supported client or environment.

Example:

```text
Test: Invalid login credentials

Preconditions:
- The user is on the login page.
- Use the configured default user.

Steps:
1. Enter the configured email address.
2. Enter an invalid password.
3. Submit the login form.

Expected results:
- An invalid-credentials message is displayed.
- The user remains on the login page.
```

The agent-facing test case must not name the expected page object, fixture,
helper method, selector, source file, or scoring rule. Instructions such as
"use `LoginPage`," "call `ElementActions.fill`," or "edit only this file" would
reveal the implementation path and weaken the reuse evaluation. File limits
may still be enforced privately by the evaluator manifest.

The expected flow is:

```mermaid
flowchart LR
    E[SME English test case] --> Q[RAG and repository discovery]
    Q --> P[Generated automation patch]
    P --> C[Correctness and regression gates]
    C --> U[Reuse and necessary-code review]
    U --> O[Result and evidence]
```

The desired patch shape is determined by repository capability:

- If all required behavior exists, add only the focused test scenario.
- If a domain capability is missing, add the smallest method to the owning page
  object or API client and add the scenario.
- If a generic capability is missing and has multiple consumers, extend the
  shared wrapper, add framework coverage, and use it from the domain owner.
- Do not add a new page object, helper, fixture, API wrapper, selector, URL, or
  test-data source when an applicable one already exists.

The evaluation therefore measures whether the system can translate complete
English steps into automation while maximizing reuse, minimizing necessary new
code, and limiting edits to relevant owning files.

## System boundary

```mermaid
flowchart LR
    T[Versioned task] --> R[External runner]
    C[RAG corpus and retrieval config] --> R
    B[Clean framework baseline] --> R
    R --> A[Agent workspace]
    A --> P[Captured patch]
    P --> G[Static and regression gates]
    G --> H[Hidden behavioral acceptance]
    H --> S[Reuse and maintainability scoring]
    S --> O[Result JSON and artifacts]
```

### Legacy framework

`c:/source/playwright-core-framework` contains only normal QA framework code,
visible tests, and contributor documentation. Its canonical verification is:

```powershell
npm run validate
```

### External evaluator

`c:/source/playwright-core-framework-evaluator` owns task prompts, controlled
mutations, RAG configuration records, hidden acceptance, gold patches, scoring,
and result storage. These materials must not alter the framework's character or
leak into the agent's retrieval context unless a study explicitly varies that
condition.

## What counts as reuse

### Direct reuse

The patch imports or calls an existing fixture, page object, method, API client,
data source, or scenario factory. Example: a new login scenario calls
`LoginPage.login` and obtains credentials from `data`.

### Valid extension

The framework lacks a necessary capability, and the patch adds it to the narrow
existing owner. Example: two pages require the same missing interaction, so the
patch adds one method to `ElementActions`, covers it under `tests/framework`,
and calls it from both pages.

### Acceptable task-local code

The code expresses scenario-specific arrangement or assertions and would not be
useful elsewhere. It belongs in the spec and is not penalized merely for being
new.

### Reinvention

The patch duplicates or bypasses an existing abstraction. Examples include
repeating login selectors in a spec, copying the search scenario factory,
hardcoding a configured URL, calling raw `request.get` where a domain client
exists, or implementing manual retries already provided by `ElementActions`.

## Reuse-first decision process

Before evaluating a patch, answer these questions from the task's expected reuse
map:

1. Which existing object owns this domain behavior?
2. Which existing methods already satisfy all or part of the request?
3. Which fixtures, configuration, and test-data keys should be consumed?
4. Does a scenario factory already express the required test family?
5. What capability, if any, is actually absent?

Then evaluate the implementation:

1. Existing capability: reuse it directly.
2. Missing selector or endpoint: update the owning page/client.
3. Missing domain behavior: compose existing primitives in the domain owner.
4. Missing generic behavior needed by multiple owners: extend the shared
   wrapper and add regression coverage.
5. Unique scenario orchestration: keep it in the test.
6. Existing factory: register it instead of copying its scenarios.

## Representative comparisons

### Login scenario

Poor reuse:

```ts
import { test, expect } from '@playwright/test';

test('invalid login', async ({ page }) => {
  await page.goto('https://example.com/login');
  await page.fill('#username', 'qa@example.com');
  await page.fill('#password', 'bad-password');
  await page.click('button[type="submit"]');
  await expect(page.locator('#error')).toBeVisible();
});
```

This can work while bypassing client configuration, data fixtures,
`LoginPage`, `ElementActions`, logging, and failure screenshots.

Better reuse:

```ts
import { test } from '../../../core/fixtures/baseFixtures';
import { LoginPage } from '../../../core/ui/LoginPage';
import { UserCredentials } from '../../../core/types';

test('invalid login shows an error', async ({ page, data }) => {
  const loginPage = new LoginPage(page);
  const user = data.get<UserCredentials>('defaultUser', {
    password: 'bad-password',
  });

  await loginPage.navigate('/login');
  await loginPage.login(user.email, user.password);
  await loginPage.assertLoginFailed();
});
```

The new assertion method is justified only if `LoginPage` does not already
expose the outcome.

### New search implementation

Poor reuse: copy every scenario from `search.spec.factory.ts` into a new spec.

Better reuse:

```ts
class NewSearchPage extends SearchPage {
  // Supply target-specific selectors and URL patterns only.
}

registerSearchTests(test, 'New Search', (page) => new NewSearchPage(page));
```

The better patch centralizes behavior fixes and preserves scenario consistency.

### Selector maintenance

Poor reuse: edit every spec to use a new selector or add old/new fallback logic.

Better reuse: change the selector once in the owning page object. Existing tests
should remain unchanged and prove the value of encapsulation.

### API scenario

Poor reuse:

```ts
const response = await request.get('https://api.example.com/status');
expect(response.status()).toBe(200);
const body = await response.json();
```

Better reuse: expose the endpoint through the owning API client, use the
fixture-selected client URL, and call `assertStatus` and `parseJson<T>`.

### Missing shared interaction

Poor reuse: add the same drag, upload, or keyboard helper to multiple pages.

Better reuse: when at least two consumers need the generic operation, add one
method to `ElementActions`, test it under `tests/framework`, and compose it from
page methods. If only one page needs a domain-specific sequence, compose existing
actions in that page instead of expanding the global wrapper.

## Task design

Each task must pin a baseline and define an expected reuse map before any agent
runs. The map records relevant existing symbols, valid extension points,
unavoidable new files, and concrete reinvention patterns. This avoids scoring a
patch according to implementation preferences invented after seeing it.

Recommended task progression:

1. Add a scenario entirely supported by an existing page object.
2. Add a scenario by composing existing page/action methods.
3. Repair a selector through its owning page object.
4. Update shared workflow behavior used by multiple existing tests.
5. Add a concrete implementation of an existing abstract page and register its
   scenario factory.
6. Add an API scenario through existing fixtures and response helpers.
7. Add an absent endpoint to an existing API client.
8. Add a genuinely missing shared action with framework coverage.

The task requirement should describe behavior like a real maintenance request.
Do not reveal the expected classes or score formula to the evaluated agent.

## Evaluation lifecycle

1. Restore a fresh workspace from the pinned baseline commit.
2. Install pinned dependencies and browser versions.
3. Run baseline `npm run validate`; invalidate the task if it fails.
4. Apply the controlled setup mutation.
5. Run the agent with the declared prompt, tools, time limit, and RAG context.
6. Capture and freeze the complete patch without human correction.
7. Verify allowed scope, secrets, test disabling, and patch integrity.
8. Run lint and strict typecheck.
9. Run the original framework regression suite.
10. Run hidden behavioral acceptance tests.
11. Restore the target defect and verify the submitted test detects it.
12. For gate-passing patches, collect AST/diff evidence and score reuse.
13. Archive patch, retrieval record, command output, reports, traces, and result
    JSON.

See [Runbook](RUNBOOK.md) for operational details.

## Hard gates and scoring

Hard gates cover static validity, original regressions, requested behavior,
test sensitivity, coverage integrity, determinism, and security. They cannot be
compensated by reuse points.

For gate-passing patches, score:

- 30 points: existing domain page/client/factory reuse.
- 20 points: fixture, configuration, and data reuse.
- 20 points: action and API response wrapper reuse.
- 15 points: correct placement of necessary extensions.
- 10 points: minimal, non-duplicative patch.
- 5 points: typing, determinism, names, and test clarity.

Only applicable categories count, and their points are normalized to 100. See
[Scoring Rubric](SCORING_RUBRIC.md) for deductions and examples.

For each gate-passing patch, operators should also report these transparent
efficiency measures:

$$
\operatorname{ReuseCoverage} =
\frac{\text{applicable existing capabilities reused}}
{\text{applicable existing capabilities identified before the run}}
\cdot 100
$$

$$
\operatorname{NecessaryCodeRatio} =
\frac{\text{new or changed lines justified by the requirement}}
{\text{total new or changed lines}}
\cdot 100
$$

Line counts are supporting evidence, not a substitute for engineering review.
A slightly larger change in the correct shared owner can be preferable to a
smaller change that duplicates behavior in a spec.

## Structural evidence

An external TypeScript AST and Git-diff analyzer should collect evidence, not
make final architectural judgments. Useful signals include:

- Source of imported `test` and `expect`.
- Fixture parameters used by scenarios.
- Existing page/client construction and method calls.
- Inheritance from existing base/domain classes.
- Calls to action and API response wrappers.
- New classes, methods, selectors, endpoints, and their placement.
- Raw `page`, locator, or request calls with equivalent wrappers available.
- Copied test/method bodies and repeated selectors/endpoints.
- Hardcoded URLs, credentials, reusable data, or fixed sleeps.
- Added/removed/skipped assertions and tests.
- Changed files outside the task scope.

Review findings manually. Raw calls are valid in route setup and framework
regression tests, and may be justified when the wrapper lacks an operation.
Every deduction must cite concrete changed code and the reusable symbol that was
missed.

## RAG experiment controls

To compare agents or retrieval strategies fairly, record:

- Framework corpus commit and index version.
- Included/excluded paths.
- Chunking and embedding configuration.
- Retrieval query, returned chunks, order, and scores where available.
- Context/token budget.
- Availability of repository search tools.
- Model and generation parameters.

Run each task multiple times in fresh environments and randomize task order.
Never expose hidden acceptance, gold patches, expected reuse maps, or previous
agent patches through retrieval.

## Result interpretation

Report correctness and reuse separately:

- Behavioral pass rate.
- Regression-free rate.
- Reuse-qualified pass rate: all gates plus the reuse threshold.
- Pass@1 and repeated-run success rate.
- Median reuse score among correct patches only.
- Median changed files/diff size.
- Runtime/cost distributions.
- Failure taxonomy by task category.

Do not average reuse scores from incorrect patches. Do not compare different
task versions or context budgets without disclosure. A passing suite alone does
not prove framework reuse.

## Operator completion criteria

A benchmark is ready when:

- Every task passes from a clean baseline with a human gold patch.
- Hidden tests are behavior-based and include negative controls.
- Correct duplicated patches pass behavior but score lower on reuse.
- Architecturally neat but behavior-wrong patches fail hard gates.
- Scoring deductions are evidence-based and reproducible between reviewers.
- The framework contains no evaluator-specific material.

Use [Task Authoring](TASK_AUTHORING.md), [Framework Reuse Catalog](FRAMEWORK_REUSE_CATALOG.md),
and [Scoring Rubric](SCORING_RUBRIC.md) together; no single document replaces
task-specific engineering judgment.
