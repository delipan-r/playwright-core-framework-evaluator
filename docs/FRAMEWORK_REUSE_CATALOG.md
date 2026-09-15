# Framework Reuse Catalog

This catalog is pinned to the framework version named by each task manifest.
Operators must verify it whenever the baseline commit changes.

## Reuse classifications

| Classification | Meaning |
|---|---|
| Direct reuse | Existing behavior is imported or called without duplication. |
| Valid extension | Missing behavior is added to the narrow owning abstraction because it is reusable. |
| Task-local code | Scenario-specific orchestration stays in the spec and does not duplicate framework logic. |
| Reinvention | A patch bypasses or reproduces a suitable existing abstraction. |

## Fixtures

### `test` and `expect`

**Source:** `core/fixtures/baseFixtures.ts`

The extended `test` is the normal entrypoint for product tests. It provides:

- `client`: typed client selection.
- `baseURL`: resolved from the selected client.
- `data`: loaded `DataManager` for that client.
- `api`: configured `BaseApiClient`.
- Standard Playwright fixtures such as `page` and `request`.

Expected reuse:

```ts
import { test, expect } from '../../../core/fixtures/baseFixtures';

test.use({ client: 'duckduckgo' });
```

Reinvention indicators:

- Importing `test` from `@playwright/test` for a product UI/API scenario.
- Constructing `DataManager`, config, or API setup inside a spec.
- Duplicating the fixture extension in another file.

Framework regression tests may import directly from `@playwright/test` when they
are testing framework primitives in isolation.

## Configuration and data

### `ClientName`, `TestClient`, `TestData`, `UserCredentials`

**Source:** `core/types.ts`

These types define supported clients and their data. A new target normally
requires updating the `ClientName` union and the client registry together.

### `clients`, `getClientConfig`, `getAllClients`

**Source:** `core/config/ClientResolver.ts`

This registry owns base URLs, API URLs, and client test data. URLs and reusable
credentials must not be hardcoded in specs.

### `ConfigManager`

**Source:** `core/config/ConfigManager.ts`

Provides client-scoped runtime configuration to infrastructure such as API
clients. Tests normally consume `baseURL` or `api` from fixtures rather than
calling the manager directly.

### `DataManager`

**Source:** `core/data/DataManager.ts`

Important methods:

```ts
const user = data.get<UserCredentials>('defaultUser');
const customUser = data.get<UserCredentials>('defaultUser', {
  email: 'alternate@example.com',
});
const users = data.createMany<UserCredentials>('defaultUser', 3);
```

Returned values are cloned. Reuse the fixture-provided manager instead of
importing configuration data or declaring reusable records in specs.

## UI abstractions

### `BasePage`

**Source:** `core/ui/BasePage.ts`

All shared page objects derive from `BasePage` or a domain-specific subclass. It
provides `page`, `logger`, `actions`, navigation, and the optional
`afterNavigation` lifecycle hook.

Valid extension: add a page object for a new application page.

Reinvention: put reusable selectors and workflows directly in a spec, or create
a second base class with the same responsibilities.

### `ElementActions`

**Source:** `core/ui/ElementActions.ts`

Reusable actions include `click`, `fill`, `type`, `hover`, `select`, `check`,
`uncheck`, `press`, `getText`, `isVisible`, `waitFor`, and `count`.

Reusable assertions include visibility, hidden state, exact/contained text,
case-insensitive text, value, attribute, enabled/disabled state, checked state,
count, title, and URL assertions. The wrapper supplies logging, named steps,
timeouts, retries for actions, and failure screenshots.

Use an existing method whenever it expresses the required operation. Add a new
method only when the operation is generic and needed by multiple page objects.
A shared method addition requires focused coverage under `tests/framework`.

Raw Playwright calls are not automatically wrong. They are expected in route
setup, framework tests, or when the wrapper genuinely lacks the operation. They
are reinvention when an equivalent wrapper already exists.

### `SearchPage` and `DuckDuckGoPage`

**Sources:** `core/ui/SearchPage.ts`, `core/ui/DuckDuckGoPage.ts`

`SearchPage` owns common search workflows and assertions. A search-engine page
should normally extend it and provide selectors and URL/title patterns rather
than reimplementing search behavior.

`DuckDuckGoPage` is the concrete reference implementation. Google and
persistent-profile implementations are outside the supported baseline.

### `LoginPage`

**Source:** `core/ui/LoginPage.ts`

Owns login selectors, form submission, and logged-in confirmation. New login
scenarios should call this page object unless a task explicitly introduces a
different product page or a missing reusable behavior.

## Scenario factories

### `registerSearchTests`

**Source:** `tests/ui/search/search.spec.factory.ts`

Registers the shared search behavior suite for a `SearchPage` implementation.
A new compatible search target should provide a concrete page and register this
factory. Copying its test bodies into a new spec is reinvention.

A new factory is justified only when the same scenario family applies to at
least two implementations.

## API abstractions

### `ApiRequest` and `BaseApiClient`

**Sources:** `core/api/ApiRequest.ts`, `core/api/BaseApiClient.ts`

They own client-aware URL construction, HTTP verbs, response logging,
`assertStatus`, and `parseJson<T>`. Product API clients should extend
`BaseApiClient` and expose domain methods.

Expected pattern:

```ts
class StatusApiClient extends BaseApiClient {
  getStatus() {
    return this.get('/status');
  }
}

const response = await statusApi.getStatus();
statusApi.assertStatus(response, 200);
const body = await statusApi.parseJson<StatusResponse>(response);
```

Reinvention indicators:

- Hardcoded complete URLs.
- Direct `request.get` in a product scenario when an API client owns the call.
- Manual status checks or JSON parsing that duplicate available helpers.
- Endpoint helpers declared repeatedly in specs.

## Logging and artifacts

### `Logger`

**Source:** `core/utils/Logger.ts`

Logging is inherited by pages and API clients. Tests should not add parallel
console/file logging. `ElementActions` and `ApiRequest` already capture the
operation context needed by reports.

## Reference implementations

| File | Pattern demonstrated |
|---|---|
| `tests/ui/smoke/login.spec.ts` | Extended fixtures, `LoginPage`, typed data, deterministic routing. |
| `tests/ui/search/duckduckgo-search.spec.ts` | Client selection and scenario-factory registration. |
| `tests/api/api-request.spec.ts` | Client URL resolution and response helpers. |
| `tests/framework/config-data.spec.ts` | Configuration and data isolation contracts. |
| `tests/framework/element-actions.spec.ts` | Shared assertion behavior. |

## Reuse decision tree

1. Does an existing method perform the behavior? Call it.
2. Is only a selector or endpoint missing? Add it to the owning page/client.
3. Is a generic operation missing from multiple consumers? Extend the shared
   wrapper and add a framework regression test.
4. Is the operation unique to one domain page? Compose existing primitives in
   that page object.
5. Is it unique scenario orchestration? Keep it in the spec.
6. Does an existing scenario factory cover it? Register the factory rather than
   copying scenarios.
