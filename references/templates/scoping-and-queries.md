# Templates: owner/tenant scoping and cross-model queries

**Contents**

1. Choosing a scoping model
2. Team/organization tenancy (global scope, fails closed)
3. Query classes for cross-model reads and reports
4. Scoping checklist

## 1. Choosing a scoping model

A forgotten `where('user_id', ...)` is a data leak, not a bug. So scoping
must live in **one place per model**, never be retyped in each query.

| App shape | Use |
| --- | --- |
| Records belong to a single user, and admins rarely need cross-user access | `OwnedByUser` trait with an explicit `ownedBy($user)` local scope (`templates/core.md` §1) |
| Records belong to a team/organization/account, and nearly every query must be filtered | `BelongsToTenant` trait with a **global scope** (§2) |
| Separate database per tenant | A tenancy package (e.g. stancl/tenancy). Out of scope here |

The local scope is explicit. You can see it in every query, and a missing
`ownedBy()` is visible in review. The global scope is implicit. You can't
forget it, but you must opt out deliberately. Pick one per project and don't
mix them for the same model.

In both cases:

- **Single records** loaded by route model binding are covered by the
  Policy (owner) or by the global scope (tenant, where another tenant's id
  returns 404).
- **Validation rules** that reference other tables (`exists`, `unique`) add
  the owner/tenant condition.
- **Cache keys** include the owner/tenant id.

## 2. Team/organization tenancy

### Current tenant holder

```php
namespace App\Support;

use App\Exceptions\TenantNotResolvedException;

final class CurrentTenant
{
    private ?int $id = null;

    public function set(int $id): void
    {
        $this->id = $id;
    }

    public function id(): int
    {
        // Fail closed: a query with no tenant must throw, never return every tenant's rows.
        return $this->id ?? throw new TenantNotResolvedException;
    }
}
```

Register it as **scoped**, not as a singleton, so it resets between requests
and queued jobs (this matters under Octane and long-running workers):

```php
// AppServiceProvider::register()
$this->app->scoped(CurrentTenant::class);
```

### Trait + global scope

```php
namespace App\Models\Scopes;

use App\Support\CurrentTenant;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Scope;

class TenantScope implements Scope
{
    public function apply(Builder $builder, Model $model): void
    {
        $builder->where($model->qualifyColumn('team_id'), app(CurrentTenant::class)->id());
    }
}
```

```php
namespace App\Models\Concerns;

use App\Models\Scopes\TenantScope;
use App\Models\Team;
use App\Support\CurrentTenant;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

trait BelongsToTenant
{
    protected static function bootBelongsToTenant(): void
    {
        static::addGlobalScope(new TenantScope);

        static::creating(function (Model $model) {
            $model->team_id ??= app(CurrentTenant::class)->id();
        });
    }

    public function team(): BelongsTo
    {
        return $this->belongsTo(Team::class);
    }
}
```

`team_id` stays out of `$fillable`. The `creating` hook sets it.

### Resolving the tenant per request

```php
namespace App\Http\Middleware;

use App\Support\CurrentTenant;
use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class SetCurrentTenant
{
    public function __construct(private readonly CurrentTenant $tenant) {}

    public function handle(Request $request, Closure $next): Response
    {
        if ($user = $request->user()) {
            $this->tenant->set($user->current_team_id);
        }

        return $next($request);
    }
}
```

It must run **after authentication and before route model binding**.
Otherwise binding queries run without a tenant and throw. In
`bootstrap/app.php`:

```php
use App\Http\Middleware\SetCurrentTenant;
use Illuminate\Routing\Middleware\SubstituteBindings;

->withMiddleware(function (Middleware $middleware) {
    $middleware->appendToGroup('api', SetCurrentTenant::class);
    $middleware->prependToPriorityList(before: SubstituteBindings::class, prepend: SetCurrentTenant::class);
})
```

(On older 11.x releases without `prependToPriorityList`, set the full list
with `$middleware->priority([...])`.)

### Queued jobs and commands

A job runs in a fresh scope with no tenant. Pass the id explicitly and set
it in job middleware:

```php
namespace App\Jobs\Middleware;

use App\Support\CurrentTenant;
use Closure;

class SetTenant
{
    public function __construct(private readonly int $teamId) {}

    public function handle(object $job, Closure $next): void
    {
        app(CurrentTenant::class)->set($this->teamId);

        $next($job);
    }
}
```

```php
// in the job
public function __construct(public readonly Invoice $invoice) {}

public function middleware(): array
{
    return [new SetTenant($this->invoice->team_id)];
}
```

`SerializesModels` restores models with global scopes disabled, so the
model itself deserializes fine. It's the queries inside `handle()` that need
the tenant set.

Cross-tenant work (admin panels, scheduled commands that loop over every
team) opts out **explicitly**, so it can be found with grep:

```php
Invoice::withoutGlobalScope(TenantScope::class)->where(...);
```

Flag any `withoutGlobalScope(TenantScope::class)` outside admin or console
code in review.

## 3. Query classes for cross-model reads and reports

A repository owns the read paths of **one model** and returns that model.
When a read joins several models or returns aggregates instead of models
(dashboards, reports, exports, search across types), it goes in a Query
class:

```
app/Queries/{Name}Query.php       one read use case, public handle()
```

Rules:

- **Read-only.** It never writes, dispatches or notifies.
- **Scoped first.** It takes the owner/tenant as an argument (or relies on
  the global scope), and applies that as the first condition.
- **Returns plain data**: arrays, a Collection of small readonly DTOs or a
  paginator. Not half-hydrated models with surprise attributes.
- The **query builder and raw expressions are fine here**. This is the place
  for them.
- Index the join and group columns it uses.
- The controller calls it directly, like a repository read.

```php
namespace App\Queries;

use App\Enums\InvoiceStatus;
use App\Models\User;
use Carbon\CarbonImmutable;
use Illuminate\Support\Collection;
use Illuminate\Support\Facades\DB;

final class RevenueByClientQuery
{
    /** @return Collection<int, array{client_id: int, client_name: string, paid_cents: int, invoice_count: int}> */
    public function handle(User $user, CarbonImmutable $from, CarbonImmutable $to): Collection
    {
        return DB::table('invoices')
            ->join('clients', 'clients.id', '=', 'invoices.client_id')
            ->where('invoices.user_id', $user->id)
            ->where('invoices.status', InvoiceStatus::Paid->value)
            ->whereBetween('invoices.created_at', [$from->startOfDay(), $to->endOfDay()])
            ->groupBy('clients.id', 'clients.name')
            ->orderByDesc('paid_cents')
            ->get([
                'clients.id as client_id',
                'clients.name as client_name',
                DB::raw('SUM(invoices.amount_cents) as paid_cents'),
                DB::raw('COUNT(*) as invoice_count'),
            ])
            ->map(fn ($row) => [
                'client_id' => (int) $row->client_id,
                'client_name' => $row->client_name,
                'paid_cents' => (int) $row->paid_cents,
                'invoice_count' => (int) $row->invoice_count,
            ]);
    }
}
```

`DB::table()` bypasses Eloquent global scopes. With tenant global scopes,
either start from the Eloquent model (`Invoice::query()->join(...)`) or add
the tenant condition by hand, as above.

Controller:

```php
public function revenueByClient(RevenueReportRequest $request, RevenueByClientQuery $query): JsonResponse
{
    return $this->successResponse($query->handle(
        $request->user(),
        CarbonImmutable::parse($request->validated('from')),
        CarbonImmutable::parse($request->validated('to')),
    ));
}
```

Authorize it like any other action, with a `can` middleware entry pointing
at a Policy ability such as `viewReports`.

## 4. Scoping checklist

- [ ] Every scoped model uses exactly one mechanism (`OwnedByUser` or `BelongsToTenant`).
- [ ] No hand-written `where('user_id'|'team_id', ...)` outside the trait, scope and Query classes.
- [ ] The owner/tenant column isn't fillable.
- [ ] `exists`/`unique` validation rules include the owner/tenant condition.
- [ ] Composite indexes start with the owner/tenant column.
- [ ] Cache keys include the owner/tenant id.
- [ ] Jobs carry the tenant id and set it via middleware.
- [ ] Opting out (`withoutGlobalScope`) appears only in admin/console code.
- [ ] A feature test proves user/tenant A can't read, list or modify B's records.
