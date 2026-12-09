# Templates: filters, pagination, caching

**Contents**

1. `QueryFilter` base class
2. Feature filter (allowlisted params and sort columns)
3. Wiring: controller → repository
4. Caching in the repository

## 1. `QueryFilter` base class

Filters take the plain query-string array, not the `Request`, so Actions
and Repositories never depend on HTTP. Only params named in `$filters` are
applied. Anything else in the query string is ignored. That includes method
names like `apply`, which would otherwise be callable from the URL.

```php
namespace App\Filters;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Support\Arr;

abstract class QueryFilter
{
    /** @var list<string> query params this filter accepts; each maps to a method of the same name */
    protected array $filters = [];

    protected Builder $builder;

    public function __construct(protected readonly array $params) {}

    public function apply(Builder $builder): Builder
    {
        $this->builder = $builder;

        foreach (Arr::only($this->params, $this->filters) as $name => $value) {
            // Filter methods take a string; skip arrays (?status[]=x) and empty values instead of throwing a TypeError.
            if (is_string($value) && $value !== '') {
                $this->{$name}($value);
            }
        }

        return $this->builder;
    }

    /** Stable key for the applied filters, for list caching. */
    public function cacheKey(): string
    {
        $applied = Arr::only($this->params, $this->filters);
        ksort($applied);

        return md5(json_encode($applied));
    }
}
```

## 2. Feature filter

Every column a filter queries or sorts on needs an index (see the migration
in `templates/core.md`). Sorting is limited to an explicit allowlist, so
clients can't sort on unindexed or sensitive columns.

```php
namespace App\Filters;

use App\Enums\InvoiceStatus;

class InvoiceFilter extends QueryFilter
{
    protected array $filters = ['status', 'client', 'sort'];

    private const SORTABLE = ['created_at', 'due_date', 'amount_cents'];

    public function status(string $value): void
    {
        $status = InvoiceStatus::tryFrom($value);

        if ($status !== null) {
            $this->builder->where('status', $status);
        }
    }

    public function client(string $value): void
    {
        $this->builder->where('client_id', (int) $value);
    }

    public function sort(string $value): void
    {
        $column = ltrim($value, '-');

        if (in_array($column, self::SORTABLE, true)) {
            $this->builder->orderBy($column, str_starts_with($value, '-') ? 'desc' : 'asc');
        }
    }
}
```

For text search, prefer a prefix match (`where('name', 'like', $value.'%')`),
which can use a B-tree index. Use a full-text index if you need a
substring match. A leading-wildcard `LIKE '%x%'` can't use a normal index and
scans the whole table.

## 3. Wiring

The controller passes the user, the query array and an optional page size.
It doesn't know which params exist. A list is a read, so it calls the
repository directly, with no Action in between:

```php
$page = $invoices->paginateFor(
    $request->user(),
    new InvoiceFilter($request->query()),
    $request->integer('per_page') ?: null,
);

return $this->paginatedResponse($page, InvoiceResource::class);
```

The repository scopes to the owner first, then applies the filter to an
**Eloquent** builder (`Invoice::query()`, not `->getQuery()`, which returns
a base query builder and drops eager loads and scopes). It also caps the
page size from config:

```php
public function paginateFor(User $user, QueryFilter $filter, ?int $perPage = null): LengthAwarePaginator
{
    $max = (int) config('invoices.max_per_page');
    $perPage = $perPage > 0 ? min($perPage, $max) : (int) config('invoices.default_per_page');

    $query = Invoice::query()->ownedBy($user)->with('client');

    return $filter->apply($query)->paginate($perPage);
}
```

`$request->integer('per_page')` returns `0`, not `null`, when the param is
missing, hence the `?: null` in the controller and the `> 0` guard here.

## 4. Caching in the repository

Reads are cached in the repository. Writes happen in Actions, which
shouldn't have to remember which keys to forget. So invalidate from a
**model observer**, which fires on every write path (Actions, jobs,
tinker):

```php
use Illuminate\Support\Facades\Cache;

// InvoiceRepository
public function find(int $id): ?Invoice
{
    return Cache::remember(
        self::recordKey($id),
        now()->addMinutes((int) config('invoices.cache_ttl_minutes')),
        fn () => Invoice::query()->find($id),
    );
}

public static function recordKey(int $id): string
{
    return "invoice:{$id}";
}
```

```php
namespace App\Observers;

use App\Models\Invoice;
use App\Repositories\InvoiceRepository;
use Illuminate\Support\Facades\Cache;

class InvoiceCacheObserver
{
    public function saved(Invoice $invoice): void
    {
        $this->forget($invoice);
    }

    public function deleted(Invoice $invoice): void
    {
        $this->forget($invoice);
    }

    private function forget(Invoice $invoice): void
    {
        Cache::forget(InvoiceRepository::recordKey($invoice->id));

        // Only valid on a tag-capable store (redis, memcached); see below.
        // Cache::tags(['invoices'])->flush();
    }
}
```

Attach it with `#[ObservedBy(InvoiceCacheObserver::class)]` on the model.
Observers **don't fire for mass updates** (`Invoice::query()->where(...)->update()`).
Any Action doing a bulk update must forget the affected keys itself.

Only cache lists after measuring that they're actually slow, and only on a
cache store that supports tags. The `file` and `database` stores throw an
exception on `Cache::tags()`. Without tags you can't reliably invalidate every
filtered/paginated variant. The key must include everything that changes the
result: owner/tenant, filters, page and page size.

```php
$key = "invoice:list:{$user->id}:{$filter->cacheKey()}:p{$page}:n{$perPage}";

return Cache::tags(['invoices'])->remember($key, $ttl, fn () => /* query */);
```
