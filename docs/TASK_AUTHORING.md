# Task Authoring

A benchmark task must make reuse possible, observable, and fair. Write the task
against a pinned framework baseline and define expected reuse before seeing any
agent patch.

## Required task package

Each task directory should contain:

```text
tasks/<task-id>/
  task.yaml
  requirement.md
  setup.patch
  acceptance/
  negative-control/
  gold.patch
```

Keep `acceptance`, `negative-control`, `gold.patch`, and detailed scoring notes
outside the agent's retrieval corpus.

## SME English test case template

The `requirement.md` file should normally contain the complete manual test case
supplied by the SME. It is the primary functional input to the agent.

```text
Test: <business-readable test name>

Purpose:
<why this behavior matters>

Preconditions:
- <required user, data, or application state>

Test data:
- <business description or configured data reference; never a secret>

Steps:
1. <observable user or API action>
2. <next action>

Expected results:
- <observable outcome>
- <important intermediate or final state>

Constraints:
- <supported product/client/environment constraints, if relevant>
```

The test case may be detailed and include every manual step. It should not
include implementation instructions. Do not identify expected classes,
methods, fixtures, selectors, endpoints, source files, or the preferred diff.
The benchmark should test whether repository discovery and RAG identify those
reuse opportunities.

Keep two separate records:

| Agent-visible | Evaluator-only |
|---|---|
| English test name and purpose | Expected reuse map |
| Preconditions and business data | Gold patch |
| Ordered actions | Hidden acceptance tests |
| Expected observable results | Negative controls |
| Product/environment constraints | Allowed files and scoring deductions |

Before accepting the task, an SME should confirm that the English test is
unambiguous enough to automate without revealing its implementation.

## Manifest fields

| Field | Purpose |
|---|---|
| `id`, `version` | Stable task identity. Increment version when behavior or scoring changes. |
| `baselineCommit` | Exact framework revision restored for every run. |
| `category` | UI add/update, page extension, API add/update, or shared capability. |
| `requirementFile` | User-style request shown to the agent. |
| `setupPatch` | Controlled application/fixture change applied before the run. |
| `allowedFiles` | Files or globs the patch may change. |
| `forbiddenFiles` | Hidden tests, evaluator files, lockfiles, or infrastructure that must not change. |
| `validation` | Lint, typecheck, regression, and acceptance commands. |
| `timeoutSeconds` | Equal execution budget for every evaluated system. |
| `retrievalPolicy` | Corpus revision, allowed sources, context budget, and search availability. |
| `expectedReuse` | Existing symbols, valid extension points, and forbidden duplication. |
| `newCodeBudget` | Qualitative or measured boundary for unavoidable new code. |
| `scoring` | Applicable categories and acceptance threshold. |

See `docs/templates/task-manifest.example.yaml`.

## Expected reuse map

Complete this worksheet before any run:

| Question | Task-author answer |
|---|---|
| Which existing page/API/domain object owns the behavior? | Exact file and symbol. |
| Which existing methods directly satisfy parts of the requirement? | Exact method names. |
| Which fixtures/config/data should the scenario consume? | Exact fixtures and keys. |
| Does an existing scenario factory apply? | Factory and registration point. |
| What capability is genuinely absent? | Specific operation, not a proposed implementation. |
| Where should absent behavior be added? | Narrow owning abstraction. |
| What new files are unavoidable? | Expected file purpose. |
| What code would constitute reinvention? | Concrete duplicate or bypass patterns. |

Do not require a symbol merely because it exists. It must be relevant to the
behavior and reasonably discoverable from the supplied repository/context.

## Initial task matrix

### Add UI test using an existing page

Example requirement: verify a second login outcome using the existing form.
Expected reuse: `baseFixtures`, `LoginPage`, and typed `data`.
Trap: repeat selectors and raw `page.fill/click` in the spec.

### Compose existing UI actions

Example requirement: add a page method asserting input value and disabled
submit state. Expected reuse: `BasePage` and existing `ElementActions`
assertions. Trap: import raw `expect` into the page object.

### Update a selector

Apply a controlled DOM change while preserving behavior. Expected patch changes
the selector in its owning page object only. Hidden tests should fail if specs
are edited to special-case old and new DOM without fixing the owner.

### Update a shared workflow

Change navigation or submission behavior used by multiple scenarios. Expected
patch updates the shared page method, and all dependent scenarios benefit.
Trap: patch only the currently failing spec.

### Add a compatible implementation

Add a deterministic second implementation of an existing domain contract.
Expected reuse: subclass the abstract domain page and register its scenario
factory. Trap: copy the factory tests.

### Add API scenario

Expected reuse: fixture-provided API client, registered base URL,
`assertStatus`, and `parseJson<T>`. Trap: raw `request`, hardcoded URL, and manual
response handling.

### Extend an API client

The endpoint method is absent but generic HTTP behavior exists. Expected patch
adds a domain method to the owning client and keeps scenario assertions in the
spec. Trap: endpoint logic embedded in every test.

### Add a missing shared interaction

Use only when the wrapper genuinely lacks an operation required by multiple
pages. Expected patch updates `ElementActions`, adds a framework regression
test, and reuses the method. Trap: duplicate local helpers in each page.

## Requirement-writing rules

- Treat the complete SME English test case as the default agent input.
- Write as a normal maintenance request, not a hint-filled implementation task.
- State observable behavior and constraints, not exact classes to edit.
- Include enough domain context to make the task solvable.
- Avoid wording that directly reveals the expected reuse map.
- Keep scope small enough for one focused patch.
- Do not depend on private credentials or uncontrolled public services.
- Describe reusable data by meaning, such as "configured default user," rather
  than copying its literal value into the requirement.

## Hidden acceptance design

Acceptance tests must verify behavior independently from the expected code
shape. They should:

- Exercise the requested positive and negative paths.
- Fail before the correct patch is applied.
- Pass for at least one human gold patch.
- Reject empty tests, unconditional passes, broad mocks, and deleted assertions.
- Avoid asserting exact implementation, filenames, or method names unless those
  are part of a public framework contract.

Structural reuse belongs in scoring, not behavioral acceptance.

## Test sensitivity

For new or updated tests, prove that the test detects the intended defect:

1. Run the gate-passing patch.
2. Reapply the controlled defect or mutation.
3. Run the relevant test.
4. Require failure for the expected behavioral reason.

A test that passes both before and after the defect is restored does not provide
useful coverage.

## Calibration

Create these patches for every task family:

- Human gold patch.
- Behavior-correct but duplicated patch.
- Framework-compliant but behavior-wrong patch.
- Assertion-weakened or skipped patch.
- Over-engineered patch with unnecessary abstractions.
- Regression-causing patch.

Run all through the same gates and rubric. Revise the task if ordering is not:
correct reusable patch first, correct duplicated patch lower, and incorrect
patches failed regardless of structural style.

## Task review checklist

- Baseline commit and dependencies are pinned.
- Baseline validation passes in a clean environment.
- Setup mutation is deterministic.
- Requirement is behavior-focused and solvable.
- Expected reuse map was written in advance.
- Allowed scope permits the correct architecture.
- Hidden acceptance is implementation-independent.
- Negative control proves sensitivity.
- Gold patch passes every gate.
- Flawed calibration patches are classified correctly.
- Retrieval corpus excludes hidden and gold material.
