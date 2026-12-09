# Conventions in detail

The reasoning behind the rules summarized in SKILL.md. Read only the section
the current task needs.

**Contents**

1. Layers: Actions, Services, Repositories, Queries
2. Authorization in one place
3. Owner & tenant scoping
4. Events, notifications & queued jobs
5. Query/Filter objects & pagination
6. Response envelope & error codes
7. Transactions
8. Caching
9. Logging
10. Eager loading & indexes
11. Configuration, enums & constants
12. Testing
13. Architecture tests
14. Situational conventions
15. Laravel 10 and earlier

## 1. Layers: Actions, Services, Repositories, Queries

| Class | Owns | Called by |
| --- | --- | --- |
| **Action** (`app/Actions/{Feature}/{Verb}{Noun}`) | One write use case: rules, transaction, side-effects | Controllers, jobs, listeners, commands |
| **Service** (`app/Services`) | Domain logic **shared by several Actions** (pricing, tax, totals, a third-party client wrapper) | Actions, listeners, jobs |
| **Repository** (`app/Repositories/{Model}Repository`) | Read paths for **one model**: scoping, eager loads, filters, caching | Controllers (reads), Actions (lookups) |
| **Query** (`app/Queries/{Name}Query`) | One read that **spans models** or returns aggregates | Controllers, exports, jobs |

**Why Actions instead of one service per feature.** A per-feature service
collects every use case (`create`, `update`, `markAsPaid`, `export`,
`duplicate`...) until it's hundreds of lines with a dozen dependencies. An
Action is one use case, found by name, with only the dependencies it needs.

**Where the query boundary really is.** Actions receive models and may
persist them (`save`, `update`, `delete`, `relation()->create()`) and read
their already-loaded relationships. What they must not do is **build
queries** (`where`, `join`, `with`, `DB::`). Finding records belongs in a
repository or Query. Reviewers enforce this line. Don't argue about
`$invoice->update()`.

**Why repositories are concrete by default.** With one Eloquent
implementation, an interface adds two files and a binding per model while
hiding nothing, because repositories return Eloquent models anyway. Mocking
them tests implementation details. Add an interface when a second
implementation is real (`templates/core.md` §12). In a project that already
uses interfaces everywhere, keep the existing convention.

**Why DTOs are opt-in.** A hand-written DTO for every request means touching
seven places to add one field, and partial updates need awkward "was this
provided?" tracking. Use the validated array for plain-column writes, and a
DTO (via `FormRequest::toData()`) when input is large, needs typing, or comes
from non-HTTP callers. Or use `spatie/laravel-data` if the project has it.

## 2. Authorization in one place

Each API controller implements `HasMiddleware`, and its `middleware()` lists
one `can:` entry per action. Form Requests don't define `authorize()`.

- One place to audit, and the arch test can require `HasMiddleware`.
- Runs after route model binding and before Form Request validation, so an
  unauthorized user gets a 403 rather than a 422 revealing the rules.
- Non-HTTP entry points (jobs, commands) are trusted callers and don't
  re-authorize. If an Action can be reached by a less-trusted path, call
  `Gate::forUser($user)->authorize()` inside it and say why.

If a project consistently uses Form Request `authorize()` instead, keep it.
The rule is **one mechanism per project**, not this specific one.

## 3. Owner & tenant scoping

Scoping lives in one trait per model (`OwnedByUser` local scope, or
`BelongsToTenant` global scope that fails closed), never as hand-typed
`where('user_id', ...)`. The owner/tenant column isn't fillable. `exists` and
`unique` rules, cache keys and composite indexes all include it. Jobs carry
the tenant id explicitly. Details and templates are in
`templates/scoping-and-queries.md`.

## 4. Events, notifications & queued jobs

These keep the Action focused on the core transaction by moving
side-effects into their own classes.

| Tool                 | Use for                                                                                     |
| -------------------- | ------------------------------------------------------------------------------------------- |
| **Event + Listener** | "Something happened" that may trigger several independent side-effects                      |
| **Notification**     | A user-facing message across channels (mail, database, SMS, Slack)                          |
| **Job**              | Work that is slow, unreliable (third-party API) or heavy, and shouldn't block the response  |

- **Dispatch from the Action, never the Controller**, as the last step.
- **After commit.** If the Action runs in a transaction, side-effects
  must wait for the commit. Use `ShouldDispatchAfterCommit` on events, and
  `->afterCommit()` on jobs and notifications. Otherwise a queued listener can
  read uncommitted data, or act on a write that was rolled back.
- **Event names are past tense**: `InvoiceCreated`, `OrderShipped`.
- **One listener = one side-effect.**
- **Anything that does real work implements `ShouldQueue`.** That covers
  calling an API, generating a file, sending mail or SMS, and touching many
  rows. When building a feature like this, queue it by default and say so.
- **Keep `handle()` thin.** Call an Action so the logic is testable without a queue, and the same rules apply whether the work came from HTTP, a job or a command.
- **Idempotency.** Jobs retry. Guard against double execution with unique
  constraints, checks on existing state, or `ShouldBeUnique`.
- **Laravel 11+ discovers listeners automatically.** Don't also list them
  manually, or they run twice.

Templates: `templates/async.md`.

## 5. Query/Filter objects & pagination

Use these for any list endpoint with several optional filters or sorts, so
the repository doesn't grow `if ($request->has(...))` chains:

- One `{Feature}Filter` per model that needs it, extending `QueryFilter`.
- The filter receives the **query array**, not the `Request`, so
  repositories stay free of HTTP.
- **Allowlist**: an explicit `$filters` list of accepted params, and an
  explicit list of sortable columns. Unknown params are ignored, not errors.
  Never call a method just because its name appears in the query string, and
  never pass a client-supplied column name straight into `orderBy`.
- The repository applies the filter to an Eloquent builder before paginating.
- Paginated responses use `paginatedResponse()`, which always returns the
  same `meta` shape (`current_page`, `per_page`, `total`, `last_page`).
- `?per_page=` is honoured but capped by `config('{feature}.max_per_page')`.
  Zero, negative or missing values fall back to the configured default.

Templates: `templates/lists-and-caching.md`.

## 6. Response envelope & error codes

Every endpoint returns the same top-level shape:

```json
{ "success": true, "message": "Invoice created.", "data": { } }
{ "success": true, "message": "OK", "data": [ ], "meta": { "current_page": 1, "per_page": 15, "total": 42, "last_page": 3 } }
{ "success": false, "message": "The given data was invalid.", "code": "VALIDATION_ERROR", "errors": { "amount_cents": ["…"] } }
```

- One class (`App\Http\Responses\ApiResponse`) builds the envelope.
  Controllers use it through the `ApiResponser` trait on the base
  controller. The exception handler and domain exceptions call it directly.
  Nothing builds `response()->json([...])` by hand.
- Every error carries a machine-readable UPPER_SNAKE_CASE `code` so that
  consumers can branch without string-matching messages.
- 401, 403, 404, 422, other HTTP errors and uncaught 500s are normalized in
  the exception handler. Laravel converts `ModelNotFoundException` and
  `AuthorizationException` to Symfony HTTP exceptions *before* render
  callbacks run, so handle `NotFoundHttpException` and
  `AccessDeniedHttpException`.
- In production, 500s never expose the exception message.

Templates: `templates/http-envelope.md`.

## 7. Transactions

An Action that performs **more than one write** must wrap them in
`DB::transaction()`. That means two or more create/update/delete calls,
on one model or several, or a single call that writes related rows.
Don't wrap reads or true single writes in a transaction. Dispatch
side-effects after commit (§4).

Template: `templates/async.md` §5.

## 8. Caching

- **Caching lives in the Repository.** Callers don't know whether a read was cached.
- **Invalidate from a model observer**, not from each Action, so no write path forgets it. Bulk `query()->update()` skips observers, so forget those keys explicitly.
- **Keys**: `{model}:{id}` for records, and
  `{model}:list:{scope}:{filter hash}:p{page}:n{perPage}` for lists. Always
  include every input that changes the result.
- **Invalidate on every write** that makes a key stale.
- **Cache lists only on a tag-capable store** (redis, memcached), and flush
  them by tag. The `file` and `database` stores don't support tags.
- **Only cache what's measurably expensive or hot.** Flag over-caching in
  review as readily as missing caching.
- **TTL from config**, never a bare number.

## 9. Logging

- **Business events**, logged from the Action:
  `Log::info('invoice.paid', ['invoice_id' => …, 'user_id' => …])`. Use a
  dot-notation name and IDs/scalars as context. Never log whole models or
  request bodies.
- **Job failures**: any job doing meaningful work implements `failed(Throwable $e)` and logs there.
- Read the channel name from config, and make sure it exists in `config/logging.php`.

## 10. Eager loading & indexes

- Any relationship read later (in a Resource, an Action loop or a view) is
  eager loaded in the repository with `with()` or `load()`. A Resource that
  reads `$invoice->client` across a paginated list without `with('client')`
  is an N+1 query.
- Resources read optional relationships through `$this->whenLoaded('x')`.
  Direct access lazy-loads the relationship even when the repository chose
  not to load it.
- Flag `select('*')` on wide tables when only a few columns are used.
- Every column a Filter queries or sorts on needs an index. Lists are usually
  scoped to an owner, so the useful index is often composite
  (`['user_id', 'status']`). Leading-wildcard `LIKE '%x%'` can't use a
  B-tree index. Prefer a prefix match or full-text search.

## 11. Configuration, enums & constants

Every literal with business meaning needs a home:

- **A fixed set of values** (statuses, types, roles) goes in a backed Enum,
  cast on the Model, and is referenced as `InvoiceStatus::Paid`.
- **Environment-tunable values** (TTLs, page caps, channel names, retry
  counts, URLs) go in `config/{feature}.php` (or an existing shared config)
  and are read with `config()`.
- **Fixed business rules** go in a class `const`
  (`Invoice::REFUND_WINDOW_DAYS`).
- Job `$tries` / `$backoff` properties are fine as literals. Source them from
  config only if they must change without a deploy.

Test: if the business rule changed, would this value need editing in more
than one place, or in `.env`? If so, it needs a home.

## 12. Testing

Write tests where manual testing is tedious or error-prone: money,
permissions, branching business rules. Don't write them for every CRUD
endpoint. Skip tests for trivial CRUD unless asked.

- Match the project's framework (Pest or PHPUnit).
- Factories with named states (`->paid()`, `->overdue()`).
- Test Action business rules directly against a real test database
  (`RefreshDatabase`). Mock only external boundaries (payment gateways,
  third-party HTTP), never your own repositories.
- Add Feature tests for the happy path plus the main failures: validation,
  authorization, and the key business-rule rejection.
- Tests that touch facades, the container or the database must boot
  Laravel. Laravel's default Pest config only does that for `Feature/`.

Templates: `templates/testing.md`.

## 13. Architecture tests

If the project uses Pest, enforce the layer boundaries with `arch()` in
`tests/Architecture/`:

- Controllers don't use the DB facade or query builders.
- API controllers implement `HasMiddleware`, where authorization lives.
- Actions, Services, Queries and Repositories don't use HTTP classes.
- Actions are final and expose `handle()`.
- Queries and Repositories don't dispatch events, jobs or notifications.
- If repository interfaces are used, every one is bound in the container.

`arch()` only sees imports. It can't catch `Invoice::where()` in a
controller, so it complements review rather than replacing it. Run the suite
after any change that touches layer boundaries.

## 14. Situational conventions

Adopt these when the situation arises, not up front:

- **API versioning.** When a breaking change has to ship without breaking
  existing consumers, move controllers to `Api\V1\…` / `Api\V2\…` with
  matching route files.
- **Rate limiting.** For public or third-party APIs, define limiters with
  `RateLimiter::for()` in `AppServiceProvider::boot()` and apply
  `throttle:{name}`. Expensive endpoints get stricter limits.
- **Model discipline.** Casts, relationships, simple formatting accessors and
  single-condition scopes belong on the Model. Once an accessor encodes a
  business decision ("is this overdue", based on today's date plus a status
  rule), move it to an Action or a shared Service.

## 15. Laravel 10 and earlier

| Concern                     | Laravel 11+                                     | Laravel 10 and earlier                                          |
| --------------------------- | ----------------------------------------------- | --------------------------------------------------------------- |
| Register providers          | `bootstrap/providers.php`                       | `config/app.php` → `providers`                                  |
| Exception rendering         | `bootstrap/app.php` → `->withExceptions()`      | `app/Exceptions/Handler.php` → `register()` → `$this->renderable()` |
| Listener registration       | Auto-discovered                                 | `EventServiceProvider::$listen` (unless discovery is enabled)   |
| Manual policy registration  | `Gate::policy()` in `AppServiceProvider::boot()`| `AuthServiceProvider::$policies`                                |
| Base controller             | Empty abstract class                            | Extends `Illuminate\Routing\Controller` with `AuthorizesRequests`, so `$this->authorize()` works |
| Controller middleware       | `implements HasMiddleware` + `static middleware()` | `$this->middleware('can:view,invoice')->only('show')` in the constructor |
| Model casts                 | `casts()` method                                | `$casts` property                                               |
| API routes                  | `php artisan install:api`                       | `routes/api.php` exists by default                              |
