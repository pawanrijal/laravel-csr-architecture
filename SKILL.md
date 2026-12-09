---
name: laravel-csr-architecture
description: Enforces a Controller-Service-Repository architecture and consistent conventions for Laravel projects, to keep the codebase maintainable as it grows. Use this skill whenever the user is working in a Laravel project and asks to build a new feature, endpoint, CRUD resource, controller, service, or repository; whenever they ask Claude to review, refactor, or audit existing Laravel code for consistency or architecture violations; or whenever they mention "controller", "service class", "repository", "form request", "API resource", or "Laravel architecture." Also use this when the user asks "how should I structure this" or "does this follow our pattern" for any Laravel code. Trigger even if the user doesn't explicitly name the pattern — any request to add backend logic in a Laravel app should be checked against this skill first.
---

# Laravel Controller-Service-Repository Architecture

A skill for generating and reviewing Laravel code so it consistently follows a
Controller → Service → Repository architecture, keeping business logic,
database access, and HTTP handling cleanly separated as the project grows.

## Core principle

Each layer has exactly one job. If a class starts doing another layer's job,
that's the signal to split it out — this is the main thing to check for both
when generating new code and reviewing existing code.

| Layer            | Job                                                                           | Must NOT do                                                                                       |
| ---------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| **Controller**   | Receive the HTTP request, delegate to a Service, return a response            | Contain business logic, query the database directly, contain validation logic (use Form Requests) |
| **Service**      | Business logic, orchestration, transactions, calling one or more repositories | Know about `Request`/`Response` objects, run raw Eloquent queries directly                        |
| **Repository**   | All database/Eloquent query logic for one model                               | Contain business rules or decisions                                                               |
| **Form Request** | Validate + authorize incoming input                                           | Contain business logic                                                                            |
| **API Resource** | Shape the outgoing response                                                   | Contain business logic                                                                            |

If asked to review code and a Controller contains a `DB::` call, a `Model::where(...)`
chain, or an `if` that encodes a business rule (e.g. "if user has > 3 active orders,
reject"), flag it as an architecture violation and explain which layer it belongs in.

## Folder & naming conventions

```
app/
├── Http/
│   ├── Controllers/
│   │   ├── Controller.php           (base — `use ApiResponser`, extended by every controller)
│   │   ├── Concerns/ApiResponser.php (successResponse()/errorResponse() trait)
│   │   └── Api/{Feature}Controller.php
│   ├── Requests/{Feature}/Store{Feature}Request.php
│   ├── Requests/{Feature}/Update{Feature}Request.php
│   └── Resources/{Feature}Resource.php
├── Services/{Feature}Service.php
├── DataTransferObjects/{Feature}Data.php
├── Policies/{Feature}Policy.php
├── Enums/{Feature}Status.php         (backed enum for fixed status/type values)
├── Repositories/
│   ├── Interfaces/{Feature}RepositoryInterface.php
│   └── Eloquent/{Feature}Repository.php
├── Filters/
│   ├── QueryFilter.php              (shared base class)
│   └── {Feature}Filter.php          (only for endpoints with several optional filters/sorts)
├── Events/{Feature}{PastTenseEvent}.php
├── Listeners/{OneSideEffect}.php
├── Notifications/{Feature}{Notification}.php
├── Jobs/{HeavyTask}.php
├── Models/{Feature}.php
├── Exceptions/{Feature}Exception.php   (only when the feature needs domain-specific exceptions)
└── Providers/RepositoryServiceProvider.php

config/
└── {feature}.php   (cache TTLs, pagination caps, and other tunable values)
```

Naming rules:

- Singular model name, e.g. `Invoice`, not `Invoices`.
- One repository per Eloquent model. One service per feature/use-case area
  (a service _can_ use multiple repositories — a service is not 1:1 with a model).
- Method names on repositories are data-shaped: `findById`, `findActiveByUserId`,
  `create`, `update`, `delete`. Method names on services are business-shaped:
  `placeOrder`, `cancelSubscription`, `promoteUser`.

## Dependency injection: bind interfaces, not concretes

Recommended (and what this skill generates by default): repositories are bound
to interfaces in a service provider, and services/controllers type-hint the
interface. This keeps services testable (mock the interface in unit tests) and
lets the underlying implementation change without touching callers.

```php
namespace App\Providers;

use App\Repositories\Eloquent\InvoiceRepository;
use App\Repositories\Interfaces\InvoiceRepositoryInterface;
use Illuminate\Support\ServiceProvider;

class RepositoryServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->bind(InvoiceRepositoryInterface::class, InvoiceRepository::class);
    }
}
```

Register this provider in `bootstrap/providers.php` (Laravel 11+) or
`config/app.php` (Laravel 10 and earlier). Every new repository added to a
feature needs a matching bind added here — check for this when reviewing a PR
that adds a repository.

Full boilerplate for every layer (Controller, Interface, Repository, Service,
Form Request, API Resource, custom Exception) is in `references/templates.md`.
Read that file before generating a new feature end-to-end.

## Workflow: adding a new feature/endpoint

1. **Model** — confirm the Eloquent model + migration exist.
2. **Repository interface + implementation** — data access only, in
   `app/Repositories/Interfaces` and `app/Repositories/Eloquent`. Eager load
   any relationship the response/Service will touch. Add a Filter object
   (see below) instead of ad-hoc conditionals if the list endpoint has
   multiple optional filters/sorting.
3. **Bind it** in `RepositoryServiceProvider`.
4. **DTO** — `{Feature}Data` with a `fromRequest()` named constructor, if the
   feature doesn't already have one to reuse.
5. **Policy** — add ability methods for anything beyond a one-line check.
6. **Service** — injected with the repository interface(s), takes the DTO
   (not a raw array), holds the business logic. Wrap the method in
   `DB::transaction()` if it performs more than one write. Dispatch
   Events/Notifications/Jobs from here as the last step, not from the
   Controller.
7. **Form Requests** — one per write action (`Store...Request`, `Update...Request`),
   handles validation; `authorize()` is a one-line `can()` call into the Policy.
8. **API Resource** — shapes the response for this model/feature; the
   Controller wraps it via `$this->successResponse()`/`errorResponse()` (or
   `paginatedResponse()` for lists) from the base Controller.
9. **Controller** — thin: resolve the Form Request, build the DTO, call the
   Service, wrap the result, return it. No other logic.
10. **Route** — register in the appropriate `routes/api.php` group.
11. **Tests** — see Testing below.
12. **Pre-flight** — run Pint/Larastan if configured (see below) before
    considering the feature done.

Use `references/templates.md` for copy-ready code for each of these steps.

## Form Requests & API Resources

The project already uses both — keep doing so:

- Every controller write action (`store`, `update`) takes a Form Request as its
  type-hinted parameter, never `Request $request` directly.
- Every response that returns a model or collection goes through an API
  Resource (or `ResourceCollection` for lists), never a raw model/array. When
  a Resource field comes from a relationship that's only sometimes eager
  loaded, use `$this->whenLoaded('client')` rather than accessing the
  relationship directly — direct access silently lazy-loads it even when the
  Repository intentionally left it out for a lighter response.
- Validation rules live only in the Form Request's `rules()`. Authorization
  is a one-line `can()` call in `authorize()` delegating to a Policy (see
  Policies below) — the actual rule logic never lives in the Form Request
  itself, and never in the controller or service.

## Events, Notifications & Queued Jobs

Use these to keep the Service layer focused on the core business transaction,
pushing side-effects (notify someone, generate a PDF, call a slow third-party
API) out to their own classes instead of piling them into the Service method.

| Tool                    | Use for                                                                                                                                            | Lives in                      |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| **Event + Listener(s)** | "Something happened" that may trigger multiple, independent side-effects (e.g. `InvoicePaid` → update stats, notify accounting, revoke a discount) | `app/Events`, `app/Listeners` |
| **Notification**        | A user-facing message across one or more channels (mail, database, SMS, Slack)                                                                     | `app/Notifications`           |
| **Job**                 | A unit of work that is slow, unreliable (third-party API), or CPU/IO heavy, and shouldn't block the HTTP response                                  | `app/Jobs`                    |

Rules:

- **Dispatch from the Service, never the Controller.** The Service completes
  the core transaction, then fires the event / sends the notification /
  dispatches the job as its last step.
- **Event names are past tense**: `InvoiceCreated`, `OrderShipped`,
  `SubscriptionCancelled` — they describe something that already happened.
- **One listener = one side-effect.** If `InvoicePaid` needs to update stats
  AND notify accounting, that's two listeners, not one listener doing both.
- **Any listener, notification channel, or job that does real work (calls an
  API, generates a file, sends an email/SMS, touches many rows) implements
  `ShouldQueue`.** Don't run this synchronously in the request cycle.
- **When to reach for a queued Job specifically** (vs. an Event/Listener):
  reports/exports, PDF/image/video generation, bulk data processing, sending
  digests to many users, any external API call that can be slow or fail and
  should retry. If asked to build a feature involving any of these, queue it
  by default and mention that you've done so — don't wait to be asked.
- **Keep `handle()` thin**, the same way a Controller stays thin: resolve
  dependencies, call a Service method for the actual logic if it's more than
  a few lines, so the logic stays testable independent of the queue.
- **Idempotency matters for queued work** — jobs can retry. If a job creates
  records or charges something, guard against double-execution (unique
  constraints, checking existing state) rather than assuming it runs once.

Templates for Events, Listeners, Notifications, and Jobs — including a
Service dispatching all three — are in `references/templates.md`.

## Query/Filter objects for list endpoints

For any index/list endpoint with several optional filters and/or sorting
(`GET /invoices?status=paid&sort=-amount&client=acme`), don't let that logic
pile up as `if` statements in the repository's `all()`/`paginate()` method.
Extract a Filter object instead:

- One Filter class per model that needs it: `app/Filters/InvoiceFilter.php`,
  extending a shared `App\Filters\QueryFilter` base class.
- Each allowed query param maps to a method on the Filter named after it
  (`status($value)`, `sort($value)`), which the base class calls automatically
  for any key present in the request — unrecognized params are ignored, not
  errored on.
- The repository's list method accepts the Filter and applies it to the
  Eloquent builder before pagination: `$this->model->query()->filter($filter)->paginate()`. Wire `filter()` in via a small trait on the model, or call
  `$filter->apply($query)` directly in the repository — either is fine, be
  consistent across repositories in the project.
- The Controller only builds the Filter from the request and passes it down —
  it doesn't know what params exist.

Template + base class in `references/templates.md`.

## Standardized API response envelope

Every endpoint returns the same top-level shape, success or failure, so
consumers never have to special-case a controller:

```json
// success
{ "success": true, "message": "Invoice created.", "data": { ... } }

// validation / business error
{ "success": false, "message": "The given data was invalid.", "code": "VALIDATION_ERROR", "errors": { "amount": ["The amount must be at least 0."] } }
```

- The response builders live in an `ApiResponser` trait, used by the base
  `App\Http\Controllers\Controller`. Every feature controller extends that
  base, so `$this->successResponse($data, $message, $code)` and
  `$this->errorResponse($message, $httpCode, $errors, $errorCode)` are
  available everywhere without importing anything extra — controllers never
  build `response()->json([...])` by hand.
- **`errorResponse()` takes a machine-readable `$errorCode`** (a short
  UPPER_SNAKE_CASE string like `INSUFFICIENT_STOCK` or `VALIDATION_ERROR`)
  alongside the human-readable `message`, included in the JSON as `"code"`.
  This is what lets an API consumer branch on the error programmatically
  instead of string-matching the message. A domain exception (see below)
  should carry its own code and pass it through in its `render()` method.
- Validation failures (422), not-found (404), authorization failures (403),
  and uncaught exceptions (500) are normalized to this same shape in one
  place — the exception handler (`bootstrap/app.php`'s `->withExceptions()` in
  Laravel 11+, or `app/Exceptions/Handler.php` in 10 and earlier). Since the
  handler runs outside a controller instance, it resolves the base
  `Controller` out of the container to reuse the same `errorResponse()`
  method rather than duplicating the response shape.
- Custom domain exceptions (see below) should still render through this same
  envelope, not their own one-off JSON shape.

Template in `references/templates.md`.

## Caching

- **Caching lives in the Repository, not the Service.** The Service shouldn't
  know or care whether a read was cached — that's a data-access concern.
- **Key naming**: `{model}:{id}` for single records, `{model}:list:{md5 of
filter params}` for filtered/paginated lists — always prefixed with the
  model name so keys are easy to reason about and clear in bulk.
- **Invalidate on write**: any `create`/`update`/`delete` in the repository
  forgets the relevant single-record key and, if list results are cached,
  either forgets known list keys or (preferably) uses cache tags so a whole
  model's cached lists can be flushed in one call — don't leave stale cached
  lists after a write.
- Only cache reads that are actually expensive or hit often; don't wrap every
  repository method in `Cache::remember()` by default — flag over-caching in
  review just as much as missing caching.
- **TTL comes from config** (`config('invoices.cache_ttl_minutes')`), never a
  bare `now()->addMinutes(30)` — the same rule as any other tunable number.

Template in `references/templates.md`.

## Logging

Log key business events and queued-job failures with structured context, not
free-text strings:

- **Business events** (from the Service, at the point something significant
  happens): `Log::info('invoice.paid', ['invoice_id' => $invoice->id, 'user_id' => $userId]);`
  — dot-notation event name as the message, an array of IDs/scalars as
  context. Never log a whole model or request body (may contain sensitive
  data); log identifiers and let the reader join to the DB if they need more.
- **Queued job failures**: implement the `failed(Throwable $exception)`
  method on any Job that does meaningful work, logging the failure with the
  job's key identifiers and the exception message — this is often the only
  visibility into a background failure since there's no HTTP response to see.
- Use a dedicated log channel (e.g. `jobs`) for background-work logs if the
  project's `config/logging.php` supports it, so they're easy to isolate from
  request logs.

Template in `references/templates.md`.

## Database transactions for multi-write operations

**Any Service method that performs more than one write** — two or more
`create`/`update`/`delete` calls, whether on the same repository or across
several — must be wrapped in `DB::transaction()`. This includes a single
repository call that itself triggers related writes (e.g. creating an invoice
plus its line items). The single-write example in the Service template above
already shows the pattern; apply it any time a method's success requires more
than one write to all succeed or all roll back together.

Do **not** wrap read-only methods or true single-write methods in a
transaction — it adds overhead with no benefit there.

## Pre-flight: static analysis & style

Before handing back generated/edited code as finished, check whether the
project has these configured and run them if so — don't install them
unprompted, just use what's already there:

- **Pint** (formatting): if `vendor/bin/pint` exists, run
  `./vendor/bin/pint --dirty` on changed files and apply its fixes silently.
- **Larastan/PHPStan** (static type checking): if `phpstan.neon` or
  `phpstan.neon.dist` exists, run `./vendor/bin/phpstan analyse` (or the
  project's configured command) and fix any new errors introduced by the
  change before presenting the result.
- **Architecture tests**: if `tests/Architecture/` (or similar) exists, run
  it (e.g. `php artisan test --filter=Architecture`) after a change touching
  layer boundaries, and fix any violation before presenting the result.
- If neither is configured in the project, don't block on this — just
  mention once that adding Pint + Larastan would let this check run
  automatically next time, and move on.

## Code style: imports & comments

- **Import via `use` in the header — never inline.** Every class referenced
  anywhere in the file gets a `use` statement at the top and is referred to
  by its short name in the body. Never write a leading-backslash
  fully-qualified name inline (e.g. `\App\Models\User::class` inside a method
  body, a closure, or a config array) — add `use App\Models\User;` at the top
  and write `User::class` instead. This applies everywhere a class is
  referenced, including `bootstrap/app.php`, config files, and provider
  arrays like `EventServiceProvider::$listen`.
- **No filename header comment.** Generated files start with `<?php`, the
  namespace, and `use` statements — never a leading comment restating the
  file's own path or name (e.g. don't add `// app/Models/Invoice.php` as the
  first line). The file's location is already known from where it's saved;
  repeating it adds nothing and is a common but unnecessary habit to avoid.
- **Comment only what would confuse a future reader.** Add a comment for a
  non-obvious business rule, an intentional workaround, or a piece of
  architectural reasoning that isn't visible from the code alone — not to
  restate what a line already makes obvious. `// Refund window is 14 days
from delivery, not purchase` earns a comment; `// create the invoice` above
  `$this->invoices->create($data)` doesn't. When reviewing code, flag both
  missing comments on genuinely confusing logic and redundant comments that
  just narrate the next line.

## Data Transfer Objects (DTOs)

Pass a typed DTO between Controller → Service, not a raw
`$request->validated()` array — this is what makes it possible to see
exactly what a Service method expects without opening the Form Request.

- One DTO per feature in `app/DataTransferObjects/{Feature}Data.php`, a
  `readonly` class with public readonly properties matching the model's
  writable fields (nullable for fields that are optional on update).
- A named constructor builds it from the request:
  `InvoiceData::fromRequest($request->validated())`. The Controller builds
  the DTO and passes it to the Service — the Service signature becomes
  `createInvoice(int $userId, InvoiceData $data)`, not `array $data`.
- The DTO exposes `toArray()` for the Repository's `create()`/`update()`
  calls, since Eloquent still wants an array at that boundary — the DTO is
  for the Controller/Service handoff, not a replacement for Eloquent's own
  attribute handling.
- Store and Update usually share one DTO (with nullable fields) rather than
  two near-identical classes — only split them if the shapes genuinely
  diverge.

Template in `references/templates.md`.

## Policies

Authorization rules live in a Policy, not inline in the Form Request:

- One Policy per model needing more than trivial checks:
  `app/Policies/InvoicePolicy.php`, with methods named after abilities
  (`view`, `create`, `update`, `delete`) matching Laravel's `can()` calls.
- Laravel auto-discovers policies named `{Model}Policy` in `app/Policies` for
  a model in `app/Models` — no manual registration needed for the standard
  case; only register explicitly (`Gate::policy()` in `AuthServiceProvider`
  or `bootstrap/app.php`) if the naming/location doesn't follow convention.
- A Form Request's `authorize()` should be a **one-line** `can()` call
  delegating to the Policy — e.g. `$this->user()->can('update', $this->route('invoice'))`.
  If the check needs more than that one line, the logic belongs in the
  Policy method, not the Form Request.

Template in `references/templates.md`.

## Pagination & meta conventions

Every paginated list endpoint reports the same `meta` shape inside the
standard envelope, so consumers can write one paging component for the whole
API:

```json
{
  "success": true,
  "message": "OK",
  "data": [ ... ],
  "meta": { "current_page": 1, "per_page": 15, "total": 42, "last_page": 3 }
}
```

- Add a `paginatedResponse($paginator, $resourceClass)` method to the
  `ApiResponser` trait (alongside `successResponse`/`errorResponse`) that
  pulls `data` and `meta` straight off a `LengthAwarePaginator`.
- Respect a `?per_page=` query param but cap it via a config value (e.g.
  `config('invoices.max_per_page')`), not a bare literal, so a client can't
  request the whole table in one page and the cap can be tuned per environment.

Template in `references/templates.md`.

## Query optimization: eager loading

When reviewing (or writing) any Repository method that returns models whose
relationships get accessed later — in an API Resource, a Service loop, a
Blade view — check that the relationship is eager loaded (`with([...])` in
the query, or `load([...])` after the fact) rather than left to lazy-load
inside a loop. A Resource that touches `$invoice->client->name` for a
paginated list of invoices without `with('client')` upstream is an N+1 query
waiting to happen, and it's one of the most common regressions to slip past
review even in an otherwise clean C-S-R codebase. Also flag `select('*')` on
wide tables when only a handful of columns are actually used downstream.

The matching check on the Resource side: if a relationship is only
conditionally eager loaded (some endpoints load it, some don't), the
Resource should read it with `$this->whenLoaded('client')`, not
`$this->client`. Direct access forces a lazy load whenever the caller didn't
eager load it, defeating the point of making it conditional.

## Database indexes for filtered/sorted columns

Any column a Filter object exposes as a `where`/`orderBy` target — the
columns backing `status()`, `sort()`, etc. in a `{Feature}Filter` — needs a
database index, added in the same migration that adds the Filter (or a
follow-up migration if the column already exists without one). A Filter
makes it easy to query on a column from client input; without an index that
convenience turns into a full table scan as the table grows. When reviewing
a new Filter method, check whether its column is indexed and flag it if not.

## Situational conventions (adopt when they apply)

These matter once the project reaches the situation they address — don't
add the structure preemptively.

- **API versioning** — once a breaking change needs to ship without
  affecting existing consumers, namespace new controllers under
  `App\Http\Controllers\Api\V1\...` (or `V2`) and route them from a
  matching `routes/api_v1.php`, rather than versioning from day one.
- **Rate limiting** — for public or third-party-consumed APIs, define named
  limiters with `RateLimiter::for(...)` (in `bootstrap/app.php` or
  `AppServiceProvider`) and apply `throttle:{name}` per route group;
  give expensive endpoints (PDF generation, search, bulk export) a stricter
  limit than plain CRUD reads.
- **Model layer discipline** — casts, relationships, and simple presentation
  accessors belong on the Model; local query scopes (`scopeActive()`) are
  fine as thin, reusable single-condition helpers. The moment an accessor
  starts encoding a business decision (e.g. "is this invoice overdue"
  involving today's date and a status rule) rather than just formatting data,
  move that logic to the Service — this is the most common way fat-model
  creep sneaks back into an otherwise clean C-S-R codebase.

## Configuration & constants — no hardcoded values

Don't write a magic string or number with business meaning directly into a
Controller, Service, Repository, Job, or Policy. Every such value has a home:

- **Fixed sets of business values → a backed Enum.** Statuses, types, roles
  (`'paid'`, `'pending'`, `'overdue'`) become `App\Enums\InvoiceStatus`, a PHP
  backed enum, cast on the Model (`protected function casts(): array { return
['status' => InvoiceStatus::class]; }`) and referenced everywhere as
  `InvoiceStatus::Paid` — never the bare string `'paid'` repeated across a
  Policy, a Filter, and a Service.
- **Environment-tunable numbers/strings → `config()`.** Cache TTLs,
  pagination page-size caps, queue/log channel names, retry counts — these
  belong in a `config/{feature}.php` file (or an existing config file) and
  are read via `config('invoices.cache_ttl_minutes')`, never a bare `30` or
  `'jobs'` typed inline. This is what lets a value differ between local and
  production without a code change.
- **Fixed, non-tunable business constants → a class `const`.** A rule that's
  inherent to the feature and never meant to be reconfigured per environment
  (e.g. `Invoice::REFUND_WINDOW_DAYS = 14`) is a class constant, not a config
  value and not a literal repeated wherever the rule is checked.
- A Job's own `public int $tries` / `$backoff` properties are the idiomatic
  Laravel way to declare those and are fine as typed properties — but if the
  project wants them tunable without a deploy, source them from `config()` in
  the constructor instead of a bare literal.

The test for "is this hardcoded" isn't the literal itself — it's whether the
same value would need to be updated in more than one place, or in a
`.env`/config file, if the business rule changed. If yes, it needs a home
other than an inline literal.

Templates in `references/templates.md`.

## Exception handling

Prefer typed, feature-specific exceptions over generic ones when a business
rule is violated (e.g. `InsufficientStockException` instead of a bare
`\Exception`), thrown from the Service layer. Give it a machine-readable
`code` (see the response envelope above) alongside its message, and let
Laravel's exception handler (or a `render()` method on the exception itself)
turn it into the standard HTTP response — don't catch-and-format inside the
controller.

## Testing

The project writes automated tests selectively — for features where manual
testing would be tedious or error-prone (payment flows, permission logic,
anything with several branching business rules), not for every CRUD endpoint.
When generating or reviewing such a feature:

- Prefer Pest (check `tests/` for whether the project uses Pest or PHPUnit
  syntax, and match it).
- Every model involved has a `{Feature}Factory` (`database/factories/`) with
  named states for its meaningful variations (`->overdue()`, `->paid()`)
  rather than tests building models field-by-field inline — this is what
  makes the Service/Feature tests below concise and reusable.
- Test the **Service** layer directly with a mocked repository interface for
  business-rule coverage — this is faster and more precise than only testing
  through HTTP.
- Add a Feature test hitting the endpoint for the "happy path" plus the main
  failure cases (validation failure, authorization failure, the key business
  rule rejection).
- Don't generate tests for simple CRUD with no real business logic unless the
  user asks — that's a case where manual testing is fine and tests would be
  low-value ceremony matching the project's own convention.

See `references/templates.md` for a Pest example testing a Service with a
mocked repository.

## Architecture tests (Pest arch plugin)

Most of the rules in this skill are structural — "controllers don't touch
Eloquent," "services don't know about HTTP" — which means they can be
asserted automatically instead of relying only on manual review. If the
project uses Pest, add (or extend) `tests/Architecture/ArchitectureTest.php`
with `arch()` assertions enforcing the boundaries this skill defines, e.g.:
controllers never depend on `Illuminate\Database\Eloquent\Model` or
`Illuminate\Support\Facades\DB`; services never depend on
`Illuminate\Http\Request`; every class in `Repositories/Eloquent` implements
a matching interface in `Repositories/Interfaces`. Run this suite (or point
the user to it) whenever a change touches layer boundaries — it catches
layer-bleed regressions in CI, not just at review time. Template in
`references/templates.md`.

## Reviewing existing code

When asked to review/audit/refactor code against this architecture, check for
these specific violations, in order of severity:

1. **Layer bleed** — DB queries or `Model::` calls inside a controller or
   service (should be in a repository); HTTP concerns (`request()`, session,
   `response()`) inside a service or repository.
2. **Fat controllers** — any conditional/business logic beyond
   "validate → call service → return resource."
3. **Missing interface binding** — a repository class exists but nothing binds
   its interface in `RepositoryServiceProvider`, or a service/controller
   type-hints the concrete repository class instead of the interface.
4. **Validation/authorization outside Form Requests** — manual `$request->validate()`
   calls or ad-hoc auth checks inside controllers.
5. **Unshaped responses** — a controller returning a raw model/array/collection
   instead of an API Resource.
6. **God services** — a single service handling unrelated features; suggest
   splitting by use-case area.
7. **Heavy work running synchronously** — PDF/image/video generation, bulk
   emails, or third-party API calls executed inline in a Service/Controller
   instead of a queued Job — flag as a likely source of slow requests/timeouts.
8. **Missing `ShouldQueue`** on a Listener, Notification, or Job that does
   real work (sends mail, calls an API, processes files).
9. **Fat listeners** — a single listener handling multiple unrelated
   side-effects instead of being split one-side-effect-per-listener.
10. **Filter logic inline in the repository** — a growing stack of `if
($request->has(...))` conditionals in a list method instead of a Filter
    object.
11. **Inconsistent response shapes** — a controller returning raw
    `response()->json([...])` instead of the base Controller's
    `$this->successResponse()`/`errorResponse()`, or an error response with a
    different shape than other endpoints.
12. **Multi-write Service methods without a transaction** — two or more
    writes (same or different repositories) that aren't wrapped in
    `DB::transaction()`, risking partial writes on failure.
13. **Caching in the wrong layer or missing invalidation** — cache logic
    inside a Service instead of the Repository, or a write method that
    doesn't forget/invalidate the cache keys it just made stale.
14. **Unstructured or unsafe logging** — free-text log strings instead of a
    dot-notation event + context array, whole models/request bodies logged
    directly, or a queued Job with no `failed()` method to log failures.
15. **Static analysis skipped** — if the project has Pint/Larastan configured
    and the change wasn't run through them before being presented as done.
16. **Inline fully-qualified class names or filename header comments** — a
    `\App\...` reference used directly in code instead of a `use` import at
    the top, or a file starting with a comment stating its own path.
17. **Comment quality** — comments that just restate the next line (remove),
    or a non-obvious business rule/workaround with no comment explaining it
    (add one).
18. **N+1 queries / missing eager loading** — a relationship accessed inside
    a loop, an API Resource, or a Service without `with()`/`load()` upstream
    in the repository; also flag `select('*')` on wide tables when only a
    few columns are used downstream.
19. **Untyped data crossing layers** — a Service method taking `array $data`
    instead of a DTO, when the feature already has (or should have) one.
20. **Authorization logic misplaced** — real rule logic inside a Form
    Request's `authorize()` instead of a Policy, or `authorize()` doing more
    than a single `can()` call.
21. **Inconsistent pagination** — a list endpoint returning a paginator
    without the project's standard `meta` shape, or hand-rolled paging
    instead of `paginatedResponse()`.
22. **Hardcoded values** — a status/type string repeated instead of an Enum,
    a cache TTL/page-size/retry count/channel name typed literally instead of
    read from `config()`, or a fixed business rule number with no named
    constant.
23. **Missing index on a filtered/sorted column** — a `{Feature}Filter`
    method querying a column with no corresponding migration index.
24. **Direct relationship access instead of `whenLoaded()`** in an API
    Resource, when that relationship isn't always eager loaded upstream.
25. **No factory or arch test for a meaningfully complex feature** — a
    feature warranting the Testing section's coverage but missing a
    `{Feature}Factory` with the states its tests need, or a layer-boundary
    change with no corresponding `arch()` assertion.
26. **Missing machine-readable error code** — an `errorResponse()` call or a
    domain exception rendering without a `code`, breaking the pattern other
    endpoints follow.

Report findings as a short list: file, violation, which layer it belongs in,
and a one-line fix — then offer to make the fix.
