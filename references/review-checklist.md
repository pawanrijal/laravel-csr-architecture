# Review checklist

Use this when reviewing, auditing or refactoring Laravel code against this
architecture. Items are grouped by severity. Report the higher groups first,
and don't pad a review with Tier 4 nits when Tier 1 issues exist.

## Tier 1: Security & data integrity

1. **Missing authorization.** A controller action with no `can` entry in
   its `middleware()` (or whatever single mechanism the project uses),
   especially `show`, `destroy` and custom actions.
2. **Missing owner/tenant scoping.** A list, search, report or Query not
   scoped to what the user may see. A hand-written `where('user_id', ...)`
   instead of the scoping trait. `withoutGlobalScope(TenantScope::class)`
   outside admin/console code. `DB::table()` on a tenant-scoped table with
   no tenant condition.
3. **Cross-owner references.** `exists`/`unique` validation rules that don't
   include the owner/tenant condition, so a user can attach another user's
   record by guessing its id.
4. **Mass assignment from raw input.** `$request->all()` or `$request->input()`
   passed to `create()`/`update()` instead of validated data or a DTO.
   Ownership columns (`user_id`, `team_id`) or `role`/`is_admin` in `$fillable`.
5. **Unvalidated input reaching queries.** Client-controlled column names in
   `orderBy`/`where`. Filters that call methods by query-param name without
   an allowlist. Raw SQL built with string interpolation.
6. **Multi-write Actions without a transaction**, which risks partial writes.
7. **Side-effects dispatched inside a transaction without after-commit.** An
   event, job or notification that can fire for a rolled-back write.
8. **Non-idempotent queued work.** A retryable job that creates records or
   charges money with no guard against double execution.
9. **500s leaking exception messages** in production responses.

## Tier 2: Architecture violations

10. **Query building outside repositories/Queries.** `where`, `join`,
    `with`, `DB::` or `Model::query()` in a controller, Action or Service.
    Persisting a model the Action already holds (`save`, `update`, `delete`,
    `relation()->create()`) is **not** a violation.
11. **HTTP outside the controller layer.** `request()`, session,
    `response()` or `Request` in an Action, Service, Repository or Query.
12. **Writes outside Actions.** A controller, listener, job or command that
    writes directly instead of calling an Action, which lets business rules
    be bypassed on that path.
13. **Fat controllers.** Any logic beyond "validate → (DTO) → call an Action
    or read a Repository/Query → return a Resource".
14. **Authorization in more than one place.** A mix of Form Request
    `authorize()`, inline `Gate::authorize()` and `can` middleware across one
    project. Policy logic written inline instead of in a Policy.
15. **God classes.** An Action handling several use cases (flags like
    `$mode`, many public methods), or a Service collecting unrelated
    features instead of shared domain logic.
16. **Cross-model reads in a single-model repository.** Joins and aggregates
    across models in `InvoiceRepository` instead of an `app/Queries` class.
17. **Heavy work running synchronously.** PDFs, exports, bulk mail or slow
    third-party calls inline in the request instead of a queued Job.
18. **Missing `ShouldQueue`** on a listener, notification or job that does real work.
19. **Business decisions on the Model.** An accessor or method encoding a
    business rule instead of formatting data.

## Tier 3: Correctness & performance

20. **N+1 queries.** A relationship read in a loop or Resource without
    `with()`/`load()` upstream, or a Resource reading a sometimes-loaded
    relationship directly instead of using `whenLoaded()`.
21. **Missing index** on a column a Filter or Query filters, joins, groups or
    sorts on. Composite indexes should lead with the owner/tenant column.
22. **Caching problems.** Cache logic in an Action, invalidation scattered
    across Actions instead of an observer, bulk updates that skip
    invalidation, `Cache::tags()` on a store that doesn't support it, keys
    missing owner/tenant, page or filter inputs, or caching cheap reads.
23. **Unbounded lists.** `->get()` on a table that grows without limit, or a
    page size with no config cap.
24. **Exception handler gaps.** Callbacks on `ModelNotFoundException` or
    `AuthorizationException` that never fire because Laravel converts them
    first, or a status code (401/403/404/422/500) that escapes the envelope.
25. **Tenant context lost in jobs.** A queued job on tenant-scoped models
    that doesn't carry and set the tenant id.

## Tier 4: Consistency & maintainability

26. **Unshaped or inconsistent responses.** A raw model, array or
    `response()->json()` instead of a Resource plus the envelope helpers.
    Pagination without the standard `meta`. An error without a
    machine-readable `code`.
27. **Wrong input shape.** An Action taking an array that didn't come from
    `validated()`. A DTO with nullable "maybe provided" fields used for
    PATCH, where the validated array would do. An Action called from jobs or
    commands with loose arrays where a DTO would type the contract.
28. **Unneeded abstraction.** A repository interface with exactly one
    implementation and no real second one planned (suggest removing it, if
    the project isn't consistently using interfaces). A DTO that only copies
    validated keys 1:1. A repository for a model that has no query logic.
29. **Hardcoded values.** Repeated status strings instead of an Enum,
    tunables typed inline instead of read from `config()`, or business rule
    numbers with no named constant.
30. **Filter logic inline in a repository** instead of a Filter object.
31. **Fat or multi-purpose listeners.** One listener doing several
    side-effects, or a listener containing logic that belongs in an Action.
32. **Unstructured logging.** Free-text messages, whole models or request
    bodies in logs, or a meaningful job with no `failed()` method.
33. **Missing tests where they matter.** A feature with money, permission or
    branching rules but no Action/Feature tests, no "user A can't see B's
    records" test, or a repeated boundary violation with no `arch()`
    assertion. Tests mocking the project's own repositories instead of
    using the database.
34. **Code style.** Inline `\App\...` class names instead of `use` imports,
    filename header comments, comments that narrate the next line, or
    confusing logic with no explanatory comment.
35. **Static analysis skipped.** Pint, Larastan or arch tests are configured
    but weren't run on the change.

## Report format

Group the findings by tier. For each finding give:
- `file:line`
- the violation (one line)
- which layer or class it belongs in
- a one-line fix

Then offer to make the fixes. If the project deliberately departs from a
rule in a consistent way (for example interfaces on every repository, or
Form Request `authorize()` everywhere), note it once as a convention, not as
a violation on every file.
