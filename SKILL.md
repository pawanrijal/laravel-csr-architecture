---
name: laravel-csr-architecture
description: Enforces a Controller-Service-Repository architecture and consistent conventions for Laravel APIs, to keep the codebase maintainable as it grows. Use this skill whenever the user is working in a Laravel project and asks to build or change a feature, endpoint, CRUD resource, controller, service, or repository; whenever they ask Claude to review, refactor, or audit Laravel code for consistency or architecture violations; or whenever they mention "controller", "service class", "repository", "form request", "API resource", "DTO", "policy", or "Laravel architecture." Also use it when the user asks "how should I structure this" or "does this follow our pattern" for Laravel code, even if they don't name the pattern.
---

# Laravel Controller-Service-Repository Architecture

Generate and review Laravel code so that it follows a
Controller → Service → Repository architecture. HTTP handling, business
logic and data access stay separate as the project grows.

Targets **Laravel 11+** (12 included). For Laravel 10 and earlier, see the
table at the end of `references/conventions.md`.

## Step 0: Match the project before writing anything

This skill describes a target architecture. The project may only partly
follow it. Before generating code, spend a few tool calls checking what
already exists:

- `composer.json`: Laravel version, Pest vs PHPUnit, Larastan, Pint.
- `app/Repositories`, `app/Services`, `app/DataTransferObjects`,
  `app/Filters`, `app/Http/Responses`: which layers are in use.
- The base `Controller` and `bootstrap/app.php`: is there a response
  envelope and an exception handler?
- One existing feature end-to-end: naming, method style, test style.

Then follow these rules:

- **Follow existing conventions** wherever they don't contradict a Tier 1 or
  Tier 2 rule in `references/review-checklist.md`. If the project names
  things `InvoiceRepo` or uses `app/Actions`, match it.
- **Don't add shared infrastructure silently.** If the base pieces are
  missing (`ApiResponse`, `QueryFilter`, `RepositoryServiceProvider`, the
  exception handler), say so and create them once as part of the change.
  Don't hand-roll a one-off alternative.
- **Don't refactor code outside the request.** Mention violations you
  notice nearby. Fix them only if asked.

## Core principle

Each layer has exactly one job. A class doing another layer's job is the
signal to split it. This is the main check both when generating and when
reviewing.

| Layer            | Job                                                                    | Must NOT                                                                           |
| ---------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **Controller**   | Authorize, take validated input, build a DTO, call a Service, return a Resource | Contain business logic, query the database, validate inline                 |
| **Form Request** | Validate, and authorize with a one-line `can()` into a Policy           | Contain business or authorization rule logic                                       |
| **Policy**       | Authorization rules                                                     | Query beyond the models it receives                                                |
| **Service**      | Business rules, orchestration, transactions, dispatching side-effects   | Touch `Request`/`Response`/session, or run Eloquent queries itself                  |
| **Repository**   | All query logic for one model: eager loading, filters, caching          | Make business decisions, or dispatch events or notifications                       |
| **API Resource** | Shape the outgoing data                                                 | Contain business logic, or trigger lazy loads                                      |

**Sanctioned exceptions**: route model binding in controllers, and
relationships, casts and single-condition scopes on Models.

## Scale to the change

Not every change needs every layer. Use the smallest set that fits, and add
the rest when their trigger appears:

| Piece                         | Add when                                                                                   |
| ----------------------------- | ------------------------------------------------------------------------------------------ |
| Controller + Form Request + Resource + Service + Repository (+ interface, binding) | **Always**, for any new resource/endpoint |
| Policy                        | Any authorization beyond "authenticated" (ownership, roles, state). In practice, most resources |
| DTO                           | The Service receives more than ~2 input fields, or the same input shape is reused           |
| Enum                          | A column holds a fixed set of business values                                                |
| Filter object                 | A list endpoint has 2+ optional filters or user-selectable sorting                           |
| Domain exception              | A business rule rejection the client must distinguish (its own error `code`)                 |
| Event / Listener              | One action triggers independent side-effects                                                 |
| Job                           | The work is slow, unreliable or heavy (see `references/conventions.md` §1)                   |
| Caching                       | A read is measurably expensive or hot. Never by default                                      |
| Tests                         | Money, permissions or branching business rules. Skip for trivial CRUD unless asked           |

For a small change to an existing feature (adding a field, tweaking a rule),
change only the affected layers: migration, Form Request rules, DTO,
Resource. Don't introduce new structure.

## Folder & naming

```
app/
├── Http/
│   ├── Controllers/
│   │   ├── Controller.php                 (abstract base, `use ApiResponser`)
│   │   ├── Concerns/ApiResponser.php      (successResponse/errorResponse/paginatedResponse)
│   │   └── Api/{Feature}Controller.php
│   ├── Requests/{Feature}/Store{Feature}Request.php, Update{Feature}Request.php
│   ├── Resources/{Feature}Resource.php
│   └── Responses/ApiResponse.php          (builds the envelope; usable outside controllers)
├── Services/{Feature}Service.php
├── Repositories/
│   ├── Interfaces/{Model}RepositoryInterface.php
│   └── Eloquent/{Model}Repository.php
├── DataTransferObjects/{Feature}Data.php
├── Policies/{Model}Policy.php
├── Enums/{Model}Status.php
├── Filters/QueryFilter.php, {Model}Filter.php
├── Events/, Listeners/, Notifications/, Jobs/
├── Exceptions/BusinessRuleException.php, {Rule}Exception.php
├── Models/{Model}.php
└── Providers/RepositoryServiceProvider.php
config/{feature}.php                        (TTLs, page caps, channels, URLs)
```

- Model names are singular (`Invoice`).
- **One repository per model.** One service per feature or use-case area. A
  service may use several repositories.
- Repository methods are data-shaped (`findById`, `paginateForUser`,
  `create`). Service methods are business-shaped (`placeOrder`,
  `markAsPaid`).
- Repositories are bound to interfaces in `RepositoryServiceProvider`, which
  is registered in `bootstrap/providers.php`. Services and controllers
  type-hint the interface. Every new repository needs a `bind()`.

## Workflow: new feature/endpoint

Read `references/templates/core.md` before generating a feature end-to-end.

1. **Migration + Model**: casts (Enums, dates), relationships, `$fillable`.
   Index every column that will be filtered or sorted.
2. **Repository interface + implementation**: queries only. Eager load what
   the Resource reads. Apply a Filter for lists.
3. **Bind** the interface in `RepositoryServiceProvider`.
4. **DTO** with `fromRequest()`. Partial updates must not null out omitted fields.
5. **Policy** with one method per ability.
6. **Service**: takes the DTO, holds the rules. Use `DB::transaction()` when
   there's more than one write. Dispatch side-effects last, after commit.
7. **Form Requests**: `rules()`, plus a one-line `authorize()`.
8. **API Resource**: use `whenLoaded()` for relationships.
9. **Controller**: thin. Every action is authorized, either by its Form
   Request or by `Gate::authorize()` for `index`/`show`/`destroy`. Respond
   through the `ApiResponser` helpers.
10. **Route** in `routes/api.php` under the auth middleware group.
11. **Tests** if the feature warrants them (see the scaling table).
12. **Pre-flight** (below).

## Rules that apply to every change

Details and reasoning for each are in `references/conventions.md`.

- **Every action is authorized.** An endpoint that is authenticated but not
  authorized is a security bug, not a style issue.
- **Only validated input crosses into the app.** Use
  `$request->validated()`, then a DTO. Never pass `$request->all()` to
  Eloquent.
- **Same response envelope everywhere**, built by `ApiResponse`. Errors carry
  a machine-readable `code`. The exception handler normalizes 401, 403, 404,
  422, other HTTP errors and 500 (`references/templates/http-envelope.md`).
- **Domain rule violations** are thrown from the Service as a
  `BusinessRuleException` subclass with its own `code`. They are never
  caught and formatted in a controller.
- **Multi-write means transaction. Side-effects go after commit.**
- **Heavy, slow or unreliable work is queued by default**, and you say that you queued it.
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
(security, then architecture, then correctness/performance, then
consistency). Report findings grouped by tier, giving `file:line`, the
violation, where it belongs and a one-line fix. Then offer to fix them.

## Output format when generating

After writing code, summarize briefly:

1. **Files** created or modified, grouped by layer.
2. **Wiring**: binds added, routes registered, config keys and env vars introduced.
3. **Skipped on purpose**: pieces from the scaling table you didn't add, and why.
4. **Pre-flight**: what ran and the result, or that nothing is configured.
5. **Follow-ups**: queued work the user must run a worker for, migrations to
   run, and nearby violations you noticed but didn't touch.

## Reference files

| File                                          | Read when                                                        |
| --------------------------------------------- | ---------------------------------------------------------------- |
| `references/templates/core.md`                | Generating a feature: migration, model, repository, DTO, service, policy, requests, resource, controller, routes, config |
| `references/templates/http-envelope.md`       | Setting up or changing `ApiResponse`, the base controller, the exception handler or domain exceptions |
| `references/templates/lists-and-caching.md`   | Building a list endpoint with filters/sorting, or adding caching  |
| `references/templates/async.md`               | Events, listeners, notifications, jobs, multi-write transactions, logging |
| `references/templates/testing.md`             | Writing factories, Service, Feature or architecture tests        |
| `references/conventions.md`                   | You need the reasoning or edge cases behind a rule, or Laravel 10 differences |
| `references/review-checklist.md`              | Reviewing, auditing or refactoring                                |
