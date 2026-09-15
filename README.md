# Playwright Framework Reuse Evaluator

This documentation describes how to evaluate whether a code-generating agent can
maintain an existing Playwright framework by reusing its established components.
The objective is not to reward generation of working code in isolation. A
successful patch must implement the requested behavior, preserve regressions,
and use the framework in the way an experienced maintainer would.

The evaluated framework remains a conventional QA repository. Agent setup, RAG
configuration, hidden acceptance tests, scoring, and result records belong in
this external evaluator workspace.

## Operator workflow

1. Read [Reuse Evaluation Guide](docs/REUSE_EVALUATION_GUIDE.md).
2. Review [Framework Reuse Catalog](docs/FRAMEWORK_REUSE_CATALOG.md).
3. Define a task using [Task Authoring](docs/TASK_AUTHORING.md) and the
   [task manifest template](docs/templates/task-manifest.example.yaml).
4. Execute the task using the [Runbook](docs/RUNBOOK.md).
5. Apply the [Scoring Rubric](docs/SCORING_RUBRIC.md).
6. Store the outcome using the
   [result record template](docs/templates/result.example.json).

## Core principle

Correctness is mandatory. Reuse is evaluated only after the patch compiles,
passes the original regression suite, and passes independent behavioral
acceptance tests. New code is justified only when the required behavior has no
suitable owner in the existing framework.

An SME may provide the entire manual test case in plain English, including
preconditions, data intent, ordered steps, and expected results. The agent must
discover the implementation path from the repository and RAG context. The SME
does not reveal page objects, fixtures, helper methods, selectors, or files.

## Repository boundary

- Framework: `c:/source/playwright-core-framework`
- Evaluator: `c:/source/playwright-core-framework-evaluator`

Do not copy evaluator documentation, hidden tests, scoring rules, gold patches,
or retrieval configuration into the framework repository.
