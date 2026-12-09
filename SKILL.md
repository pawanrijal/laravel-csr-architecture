---
name: laravel-csr-architecture
description: Enforces a layered architecture and consistent conventions for Laravel APIs (thin controllers, Form Requests, Policies, single-purpose Actions for writes, concrete repositories and Query classes for reads, owner/tenant scoping, one response envelope), to keep the codebase maintainable as it grows. Use this skill whenever the user is working in a Laravel project and asks to build or change a feature, endpoint, CRUD resource, controller, action, service, repository or query; whenever they ask Claude to review, refactor, or audit Laravel code for consistency or architecture violations; or whenever they mention "controller", "action class", "service class", "repository", "form request", "API resource", "DTO", "policy", "multi-tenant", or "Laravel architecture." Also use it when the user asks "how should I structure this" or "does this follow our pattern" for Laravel code, even if they don't name the pattern.
---

# Laravel API Architecture

Generate and review Laravel code so that HTTP handling, business rules and
data access stay separate as the project grows, without ceremony that
doesn't earn its place:

```
Controller ─ reads ─▶ Repository (one model) / Query (cross-model)
           └ writes ─▶ Action ─▶ (shared Service, if any) ─▶ Eloquent models
```

Targets **Laravel 11+** (12 included). For Laravel 10 and earlier, see the
table at the end of `references/conventions.md`.

## Step 0: Match the project before writing anything

This skill describes a target architecture. The project may only partly
follow it. Before generating code, spend a few tool calls checking what
already exists:

- `composer.json`: Laravel version, Pest vs PHPUnit, Larastan, Pint,
  `spatie/laravel-data`, a tenancy package.
- `app/Actions`, `app/Services`, `app/Repositories` (with or without
  interfaces), `app/Queries`, `app/DataTransferObjects`, `app/Filters`,
  `app/Http/Responses`: which layers are in use.
- Model traits: is there an owner/tenant scope?
- The base `Controller` and `bootstrap/app.php`: is there a response
  envelope and an exception handler?
- One existing feature end-to-end: naming, where authorization happens,
  test style.

Then follow these rules:

- **Follow existing conventions** wherever they don't contradict a Tier 1 or
  Tier 2 rule in `references/review-checklist.md`. If every repository has
  an interface, add one too. If the project authorizes in Form Requests
  everywhere, keep doing that. Consistency beats this skill's preferences.
- **Don't add shared infrastructure silently.** If base pieces are missing
  (`ApiResponse`, `QueryFilter`, the scoping trait, the exception handler),
  say so and create them once as part of the change. Don't hand-roll a
  one-off alternative.
- **Don't refactor code outside the request.** Mention violations you
  notice nearby. Fix them only if asked.

## Core principle

Each class has exactly one job. A class doing another's job is the signal
to split it. This is the main check both when generating and when
reviewing.

| Class            | Job                                                                       | Must NOT                                                               |
| ---------------- | ------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **Controller**   | Declare authorization (`can` middleware), pass validated input to an Action or call a read, return a Resource | Contain business logic, build queries, validate inline |
| **Form Request** | Validate. Optionally `toData()` to build a DTO                             | Authorize (that's the controller's middleware), hold business rules     |
| **Policy**       | Authorization rules                                                        | Query beyond the models it receives                                    |
| **Action**       | One write use case: business rules, transaction, side-effects. Persists the models it holds | Touch HTTP, build queries (`where`/`join`/`with`), handle several use cases |
| **Service**      | Domain logic shared by several Actions (pricing, tax, an API client wrapper) | Become a per-feature bucket of use cases                             |
| **Repository**   | Read paths for one model: scoping, eager loads, filters, page caps, caching | Write, make business decisions, dispatch anything                   |
| **Query**        | One read spanning several models or returning aggregates                   | Write or dispatch anything                                             |
| **API Resource** | Shape the outgoing data                                                    | Contain business logic, or trigger lazy loads                          |

**Sanctioned exceptions**: route model binding in controllers, and
relationships, casts and single-condition scopes on Models.

## Scale to the change

Use the smallest set of pieces that fits, and add the rest when their
trigger appears:

| Piece                    | Add when                                                                                     |
| ------------------------ | -------------------------------------------------------------------------------------------- |
| Controller + Form Request + Resource + Policy | **Always**, for any new resource/endpoint                       |
| Action                   | **Every write** (create, update, delete, state change). One per use case                      |
| Repository (concrete)    | The model has real read logic: owner-scoped lists, filters, finders, caching. Not for models only loaded by route binding |
| Query class              | A read joins several models or returns aggregates (dashboards, reports, exports)              |
| Service                  | Logic shared by **two or more** Actions                                                       |
| DTO                      | Many fields, input needing typing/transformation, or an Action also called from jobs/commands. PATCH uses the validated array instead |
| Repository interface     | A real second implementation exists, or the project already uses interfaces everywhere        |
| Owner/tenant scope trait | The first model that belongs to a user/team (then every such model)                           |
| Enum                     | A column holds a fixed set of business values                                                 |
| Filter object            | A list endpoint has 2+ optional filters or user-selectable sorting                            |
| Domain exception         | A business rule rejection the client must distinguish (its own error `code`)                  |
| Event / Listener         | One action triggers independent side-effects                                                  |
| Job                      | The work is slow, unreliable or heavy (see `references/conventions.md` §4)                    |
| Caching                  | A read is measurably expensive or hot. Never by default                                       |
| Tests                    | Money, permissions, scoping or branching business rules. Skip for trivial CRUD unless asked   |

For a small change to an existing feature (adding a field, tweaking a rule),
change only the affected pieces: migration, Form Request rules, the Action
or DTO if it has one, Resource. Don't introduce new structure.

## Folder & naming

```
app/
├── Actions/{Feature}/{Verb}{Noun}.php     (CreateInvoice, MarkInvoiceAsPaid; final, public handle())
├── Http/
│   ├── Controllers/
│   │   ├── Controller.php                 (abstract base, `use ApiResponser`)
│   │   ├── Concerns/ApiResponser.php
│   │   └── Api/{Feature}Controller.php    (implements HasMiddleware)
│   ├── Requests/{Feature}/Store{Feature}Request.php, Update{Feature}Request.php
│   ├── Resources/{Feature}Resource.php
│   └── Responses/ApiResponse.php
├── Repositories/{Model}Repository.php     (concrete; Contracts/ only when warranted)
├── Queries/{Name}Query.php                (cross-model reads, reports)
├── Services/{Domain}Service.php           (shared domain logic only)
├── DataTransferObjects/{Feature}Data.php  (opt-in)
├── Models/{Model}.php, Models/Concerns/OwnedByUser.php | BelongsToTenant.php
├── Policies/{Model}Policy.php
├── Enums/{Model}Status.php
├── Filters/QueryFilter.php, {Model}Filter.php
├── Events/, Listeners/, Notifications/, Jobs/, Observers/
└── Exceptions/BusinessRuleException.php, {Rule}Exception.php
config/{feature}.php                        (TTLs, page caps, channels, URLs)
```

- Model names are singular (`Invoice`).
- **Action names are verbs**: `CreateInvoice`, `SendInvoiceReminder`.
  Repository methods are data-shaped (`paginateFor`, `dueForReminder`).
  Query names describe the result (`RevenueByClientQuery`).
- Controllers **method-inject** Actions and repositories, so constructors
  don't grow with every endpoint.
- No `RepositoryServiceProvider` and no `bind()` unless interfaces are in
  use. The container resolves concrete classes automatically.

## Workflow: new feature/endpoint

Read `references/templates/core.md` before generating a feature end-to-end.

1. **Migration + Model**: casts (Enums, dates), relationships, `$fillable`
   **without** the owner/tenant column, and the scoping trait. Composite
   indexes leading with the owner/tenant column.
2. **Repository** if the model has list/finder logic: owner-scoped, eager
   loads what the Resource reads, applies a Filter, caps page size.
3. **Policy** with one method per ability.
4. **Form Requests**: `rules()` only (owner-scoped `exists` rules), plus
   `toData()` if a DTO is warranted.
5. **Actions**, one per write: rules, `DB::transaction()` for more than one
   write, side-effects dispatched after commit. Create through the owner's
   relationship (`$user->invoices()->create()`).
6. **API Resource**: use `whenLoaded()` for relationships.
7. **Controller**: implements `HasMiddleware` with one `can:` entry per
   action. Reads call the repository/Query, writes call the Action. Respond
   through the `ApiResponser` helpers.
8. **Route** in `routes/api.php` under the auth middleware group.
9. **Tests** if the feature warrants them (see the scaling table). Always
   include an "A can't see B's records" test when scoping is involved.
10. **Pre-flight** (below).

## Rules that apply to every change

Details and reasoning for each are in `references/conventions.md`.

- **Every action is authorized, in one place**: the controller's `can`
  middleware, which runs before validation. An endpoint that is
  authenticated but not authorized is a security bug, not a style issue.
- **Every query is scoped** to the owner/tenant through the model's scoping
  trait, never a hand-typed `where('user_id', ...)`. Opting out is explicit
  and limited to admin/console code (`references/templates/scoping-and-queries.md`).
- **Only validated input crosses into the app**: `$request->validated()` or
  a DTO built from it. Never pass `$request->all()` to Eloquent.
- **Every write goes through an Action**, so the same rules apply from
  HTTP, jobs, listeners and commands.
- **Query building lives in repositories and Query classes.** Actions may
  persist the models they hold, but don't `where`/`join`/`with`.
- **Same response envelope everywhere**, built by `ApiResponse`. Errors carry
  a machine-readable `code`. The exception handler normalizes 401, 403, 404,
  422, other HTTP errors and 500 (`references/templates/http-envelope.md`).
- **Domain rule violations** are thrown from the Action as a
  `BusinessRuleException` subclass with its own `code`. They are never
  caught and formatted in a controller.
- **Multi-write means transaction. Side-effects go after commit.**
- **Heavy, slow or unreliable work is queued by default**, and you say that
  you queued it. Jobs on tenant-scoped data carry the tenant id.
- **Lists are bounded**: paginated, with a page cap from config, filters and
  sorts allowlisted, and filtered columns indexed.
- **No business literals inline.** Fixed value sets go in Enums, tunables in
  `config()`, fixed rules in class constants.
- **Money is integer minor units**, never a float.
- **Code style.** Import every class with `use` (no inline `\App\...`). No
  filename header comment. Comment only non-obvious rules and workarounds,
  never narrate the code.

## Pre-flight before calling it done

Use what the project already has. Don't install tools unprompted.

- `vendor/bin/pint` exists: run `./vendor/bin/pint --dirty`.
- `phpstan.neon` / `phpstan.neon.dist` exists: run
  `./vendor/bin/phpstan analyse` and fix any new errors.
- `tests/Architecture/` exists and the change touches layer boundaries: run
  the arch tests and fix any violations.
- Tests were written: run them.
- None of these are configured: say once that adding Pint and Larastan
  would make these checks automatic, then move on.

## Reviewing existing code

Read `references/review-checklist.md` and work through it tier by tier
(security and scoping, then architecture, then correctness/performance,
then consistency). Report findings grouped by tier, giving `file:line`, the
violation, where it belongs and a one-line fix. Then offer to fix them.

## Output format when generating

After writing code, summarize briefly:

1. **Files** created or modified, grouped by layer.
2. **Wiring**: routes registered, middleware, config keys and env vars
   introduced (and binds, if interfaces are in use).
3. **Skipped on purpose**: pieces from the scaling table you didn't add, and
   why (for example "no DTO: PATCH uses validated input", "no repository:
   only loaded via route binding").
4. **Pre-flight**: what ran and the result, or that nothing is configured.
5. **Follow-ups**: queued work the user must run a worker for, migrations to
   run, and nearby violations you noticed but didn't touch.

## Reference files

| File                                           | Read when                                                        |
| ---------------------------------------------- | ---------------------------------------------------------------- |
| `references/templates/core.md`                 | Generating a feature: migration, model, scoping trait, repository, DTO, actions, policy, requests, resource, controller, routes, config, optional interface |
| `references/templates/scoping-and-queries.md`  | Team/tenant scoping, cross-model or reporting reads (`app/Queries`) |
| `references/templates/http-envelope.md`        | Setting up or changing `ApiResponse`, the base controller, the exception handler or domain exceptions |
| `references/templates/lists-and-caching.md`    | Building a list endpoint with filters/sorting, or adding caching  |
| `references/templates/async.md`                | Events, listeners, notifications, jobs, multi-write Actions, logging |
| `references/templates/testing.md`              | Writing factories, Action, Feature or architecture tests          |
| `references/conventions.md`                    | You need the reasoning or edge cases behind a rule, or Laravel 10 differences |
| `references/review-checklist.md`               | Reviewing, auditing or refactoring                                |
