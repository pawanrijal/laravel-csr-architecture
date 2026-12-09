# Review checklist

Use this when reviewing, auditing or refactoring Laravel code against this
architecture. Items are grouped by severity. Report the higher groups first,
and don't pad a review with Tier 4 nits when Tier 1 issues exist.

## Tier 1: Security & data integrity

1. **Missing authorization.** A controller action with no Form Request
   `authorize()`, no `Gate::authorize()` and no `can` middleware, especially
   `show`, `destroy` and custom actions. Or an index/list query not scoped to
   what the user may see.
2. **Mass assignment from raw input.** `$request->all()` or `$request->input()`
   passed to `create()`/`update()` instead of validated data or a DTO.
   Protected fields such as `user_id`, `role` or `is_admin` fillable from
   client input.
3. **Unvalidated input reaching queries.** Client-controlled column names in
   `orderBy`/`where`. Filters that call methods by query-param name without
   an allowlist. Raw SQL built with string interpolation.
4. **Multi-write Service methods without a transaction**, which risks partial writes.
5. **Side-effects dispatched inside a transaction without after-commit.** An
   event, job or notification that can fire for a rolled-back write.
6. **Non-idempotent queued work.** A retryable job that creates records or
   charges money with no guard against double execution.
7. **500s leaking exception messages** in production responses.

## Tier 2: Architecture violations

8. **Layer bleed.** DB queries, `DB::` or `Model::where()` in a controller or
   service (they belong in a repository). HTTP concerns (`request()`,
   session, `response()`, `Request`) in a service or repository.
9. **Fat controllers.** Any logic beyond "authorize/validate → build DTO →
   call service → return resource".
10. **Missing interface binding.** A repository whose interface isn't bound
    in `RepositoryServiceProvider`, or a service/controller type-hinting the
    concrete repository.
11. **Validation or authorization outside Form Requests/Policies.**
    `$request->validate()` in a controller, rule logic inside `authorize()`
    rather than a Policy, or `authorize()` doing more than one `can()` call.
12. **Heavy work running synchronously.** PDFs, exports, bulk mail or slow
    third-party calls inline in the request instead of a queued Job.
13. **Missing `ShouldQueue`** on a listener, notification or job that does real work.
14. **God services.** One service covering unrelated features.
15. **Business decisions on the Model.** An accessor or method encoding a
    business rule instead of formatting data.

## Tier 3: Correctness & performance

16. **N+1 queries.** A relationship read in a loop or Resource without
    `with()`/`load()` upstream, or a Resource reading a sometimes-loaded
    relationship directly instead of using `whenLoaded()`.
17. **Missing index** on a column a Filter queries or sorts on.
18. **Caching problems.** Cache logic in a Service, a write that doesn't
    invalidate its keys, `Cache::tags()` on a store that doesn't support it,
    list cache keys missing page or filter inputs, or caching cheap reads.
19. **Unbounded lists.** `->get()` on a table that grows without limit, or a
    page size with no config cap.
20. **Exception handler gaps.** Callbacks on `ModelNotFoundException` or
    `AuthorizationException` that never fire because Laravel converts them
    first, or a status code (401/403/404/422/500) that escapes the envelope.

## Tier 4: Consistency & maintainability

21. **Unshaped or inconsistent responses.** A raw model, array or
    `response()->json()` instead of a Resource plus the envelope helpers.
    Pagination without the standard `meta`. An error without a
    machine-readable `code`.
22. **Untyped data crossing layers.** A Service taking `array $data` where the feature has a DTO.
23. **Hardcoded values.** Repeated status strings instead of an Enum,
    tunables typed inline instead of read from `config()`, or business rule
    numbers with no named constant.
24. **Filter logic inline in a repository** instead of a Filter object.
25. **Fat or multi-purpose listeners.** One listener doing several side-effects.
26. **Unstructured logging.** Free-text messages, whole models or request
    bodies in logs, or a meaningful job with no `failed()` method.
27. **Missing tests where they matter.** A feature with money, permission or
    branching rules but no factory states or Service/Feature tests, or a
    repeated boundary violation with no `arch()` assertion.
28. **Code style.** Inline `\App\...` class names instead of `use` imports,
    filename header comments, comments that narrate the next line, or
    confusing logic with no explanatory comment.
29. **Static analysis skipped.** Pint, Larastan or arch tests are configured
    but weren't run on the change.

## Report format

Group the findings by tier. For each finding give:
- `file:line`
- the violation (one line)
- which layer or class it belongs in
- a one-line fix

Then offer to make the fixes. If the project deliberately departs from a
rule in a consistent way, note it once as a convention, not as a violation
on every file.
