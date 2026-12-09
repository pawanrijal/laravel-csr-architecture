# Core templates: one CRUD feature end-to-end

Copy-ready code for the layers every feature needs. Replace `Invoice` /
`invoice` with the real feature name and adjust fields, rules and business
logic. Targets Laravel 11+ (Laravel 10 differences are in
`references/conventions.md`, "Laravel 10 and earlier").

Every snippet follows the skill's code style: classes are imported with
`use`, never written inline with a leading `\`. No file starts with a comment
naming its own path. Comments appear only where something isn't obvious. No
business literal is typed inline where an Enum, config value or constant
belongs.

**Contents**

1. Migration + Model (with owner scoping)
2. Enum for status/type values
3. Repository (concrete, reads only)
4. Data Transfer Object (only when warranted)
5. Actions (one per write use case)
6. Policy
7. Form Requests (validation only)
8. API Resource
9. Controller (thin, authorizes in one place)
10. Routes
11. Config file for tunable values
12. Optional: repository interface

## 1. Migration + Model

Money is stored as integer minor units (`amount_cents`). Never use a float.
Every column a Filter queries or sorts on gets an index here.

```php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('invoices', function (Blueprint $table) {
            $table->id();
            $table->foreignId('user_id')->constrained()->cascadeOnDelete();
            $table->foreignId('client_id')->constrained()->cascadeOnDelete();
            $table->string('status');
            $table->unsignedBigInteger('amount_cents');
            $table->date('due_date');
            $table->timestamps();

            // Lists are always scoped to an owner, so index (user_id, <filter/sort column>).
            $table->index(['user_id', 'status']);
            $table->index(['user_id', 'due_date']);
            $table->index(['user_id', 'amount_cents']);
            $table->index(['user_id', 'created_at']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('invoices');
    }
};
```

Owner scoping lives in one reusable trait, so no repository hand-writes
`where('user_id', ...)`. For team/organization tenancy, use the global-scope
version in `templates/scoping-and-queries.md` instead.

```php
namespace App\Models\Concerns;

use App\Models\User;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

trait OwnedByUser
{
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }

    public function scopeOwnedBy(Builder $query, User $user): void
    {
        $query->where($this->qualifyColumn('user_id'), $user->id);
    }
}
```

```php
namespace App\Models;

use App\Enums\InvoiceStatus;
use App\Models\Concerns\OwnedByUser;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Invoice extends Model
{
    use HasFactory, OwnedByUser;

    public const REFUND_WINDOW_DAYS = 14;

    protected $fillable = ['client_id', 'status', 'amount_cents', 'due_date'];

    protected function casts(): array
    {
        return [
            'status' => InvoiceStatus::class,
            'due_date' => 'date',
        ];
    }

    public function client(): BelongsTo
    {
        return $this->belongsTo(Client::class);
    }
}
```

`user_id` is **not** fillable. Records are created through the owner's
relationship (`$user->invoices()->create(...)`), which sets the foreign key
itself, so client input can never reassign ownership. Add the inverse
`invoices(): HasMany` to `User`.

## 2. Enum for status/type values

```php
namespace App\Enums;

enum InvoiceStatus: string
{
    case Draft = 'draft';
    case Pending = 'pending';
    case Paid = 'paid';
    case Overdue = 'overdue';
}
```

## 3. Repository (concrete, reads only)

A plain class with no interface and no binding. The container injects it
automatically. It owns the **read paths for one model**: owner scoping,
eager loading, filters, page caps and caching. Writes don't go through it,
because Actions persist the models they hold (§5).

Add one only when a model has real query logic. A model that's only ever
loaded by route model binding doesn't need a repository yet.

```php
namespace App\Repositories;

use App\Enums\InvoiceStatus;
use App\Filters\QueryFilter;
use App\Models\Invoice;
use App\Models\User;
use Illuminate\Contracts\Pagination\LengthAwarePaginator;
use Illuminate\Support\Collection;

class InvoiceRepository
{
    public function paginateFor(User $user, QueryFilter $filter, ?int $perPage = null): LengthAwarePaginator
    {
        $max = (int) config('invoices.max_per_page');
        $perPage = $perPage > 0 ? min($perPage, $max) : (int) config('invoices.default_per_page');

        // Eager load what InvoiceResource reads, so a page of invoices isn't N+1.
        $query = Invoice::query()->ownedBy($user)->with('client');

        return $filter->apply($query)->paginate($perPage);
    }

    /** @return Collection<int, Invoice> */
    public function dueForReminder(): Collection
    {
        return Invoice::query()
            ->with('user')
            ->where('status', InvoiceStatus::Pending)
            ->whereDate('due_date', '<', now())
            ->get();
    }
}
```

`dueForReminder()` is unscoped on purpose because a scheduled command calls
it for every user. Name unscoped methods so the missing owner is obvious.

**Queries that span several models** (dashboards, reports, aggregates) don't
belong in any single model's repository. Put them in `app/Queries` (see
`templates/scoping-and-queries.md` §3).

## 4. Data Transfer Object (only when warranted)

Don't create a DTO by default. Choose by situation:

| Situation | Input passed to the Action |
| --- | --- |
| Partial update (PATCH) of plain columns | `$request->validated()`: absent keys are simply untouched, no null-handling needed |
| Create with a few fields that map 1:1 to columns | `$request->validated()` is fine |
| Many fields, input needs transforming/typing, or the Action is also called from jobs, commands or seeders | A DTO built by the Form Request's `toData()` |
| Project already uses `spatie/laravel-data` | A Data class instead of all of the above |

The rule that always holds is that only **validated** input crosses into the
app.

```php
namespace App\DataTransferObjects;

use Carbon\CarbonImmutable;

final readonly class InvoiceData
{
    public function __construct(
        public int $clientId,
        public int $amountCents,
        public CarbonImmutable $dueDate,
    ) {}

    public function toAttributes(): array
    {
        return [
            'client_id' => $this->clientId,
            'amount_cents' => $this->amountCents,
            'due_date' => $this->dueDate,
        ];
    }
}
```

The DTO has no nullable "maybe provided" fields. It describes a complete
input. Partial updates use the validated array instead (see the table).

## 5. Actions (one per write use case)

One class, one public `handle()` method, one use case. Controllers, jobs,
listeners and Artisan commands all call the same Action, so a business rule
added here applies everywhere.

- **Every write goes through an Action**, even a trivial one. It's one small
  file, and it's the obvious place to add a rule later.
- Actions hold business rules, transactions and side-effect dispatch.
- Actions **persist models they hold** (`$invoice->update()`,
  `$user->invoices()->create()`), but don't **build queries**
  (`where`/`join`/`with`). Finding records is a repository or Query concern.
- When several Actions share domain logic (pricing, tax, totals), extract it
  into a Service in `app/Services` and inject it. Services are for shared
  logic, not a per-feature dumping ground.

```php
namespace App\Actions\Invoice;

use App\DataTransferObjects\InvoiceData;
use App\Enums\InvoiceStatus;
use App\Models\Invoice;
use App\Models\User;

final class CreateInvoice
{
    public function handle(User $user, InvoiceData $data): Invoice
    {
        return $user->invoices()->create([
            ...$data->toAttributes(),
            'status' => InvoiceStatus::Draft,
        ]);
    }
}
```

```php
namespace App\Actions\Invoice;

use App\Enums\InvoiceStatus;
use App\Models\Invoice;

final class UpdateInvoice
{
    /** @param  array<string, mixed>  $attributes  validated input; omitted keys stay untouched */
    public function handle(Invoice $invoice, array $attributes): Invoice
    {
        $invoice->fill($attributes);

        // Pushing an overdue invoice's due date into the future makes it collectable again.
        if ($invoice->status === InvoiceStatus::Overdue
            && $invoice->isDirty('due_date')
            && $invoice->due_date->isFuture()) {
            $invoice->status = InvoiceStatus::Pending;
        }

        $invoice->save();

        return $invoice;
    }
}
```

```php
namespace App\Actions\Invoice;

use App\Models\Invoice;

final class DeleteInvoice
{
    public function handle(Invoice $invoice): void
    {
        $invoice->delete();
    }
}
```

Each of these is a single write, so none needs a transaction. For a
multi-write Action (`DB::transaction()` with side-effects after commit), see
`templates/async.md` §5.

## 6. Policy

Auto-discovered for `App\Models\Invoice`, so no registration is needed.

```php
namespace App\Policies;

use App\Enums\InvoiceStatus;
use App\Models\Invoice;
use App\Models\User;

class InvoicePolicy
{
    public function viewAny(User $user): bool
    {
        return true; // the list itself is owner-scoped in the repository
    }

    public function view(User $user, Invoice $invoice): bool
    {
        return $user->id === $invoice->user_id;
    }

    public function create(User $user): bool
    {
        return $user->hasVerifiedEmail();
    }

    public function update(User $user, Invoice $invoice): bool
    {
        return $user->id === $invoice->user_id && $invoice->status !== InvoiceStatus::Paid;
    }

    public function delete(User $user, Invoice $invoice): bool
    {
        return $user->id === $invoice->user_id;
    }
}
```

## 7. Form Requests (validation only)

Form Requests **only validate**. They have no `authorize()` method. When
it's absent, Laravel treats the request as authorized, and the real check
already ran in the controller's `can` middleware (§9), *before* validation.
That ordering matters, because an unauthorized user should get a 403, not
a 422 that leaks your validation rules.

```php
namespace App\Http\Requests\Invoice;

use App\DataTransferObjects\InvoiceData;
use Carbon\CarbonImmutable;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class StoreInvoiceRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'client_id' => ['required', 'integer', Rule::exists('clients', 'id')->where('user_id', $this->user()->id)],
            'amount_cents' => ['required', 'integer', 'min:0'],
            'due_date' => ['required', 'date', 'after:today'],
        ];
    }

    public function toData(): InvoiceData
    {
        return new InvoiceData(
            clientId: (int) $this->validated('client_id'),
            amountCents: (int) $this->validated('amount_cents'),
            dueDate: CarbonImmutable::parse($this->validated('due_date')),
        );
    }
}
```

```php
namespace App\Http\Requests\Invoice;

use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class UpdateInvoiceRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'client_id' => ['sometimes', 'integer', Rule::exists('clients', 'id')->where('user_id', $this->user()->id)],
            'amount_cents' => ['sometimes', 'integer', 'min:0'],
            'due_date' => ['sometimes', 'date', 'after:today'],
        ];
    }
}
```

Note the owner condition on `exists`. Without it, a user could attach
another user's client by guessing its id.

## 8. API Resource

```php
namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class InvoiceResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'status' => $this->status->value,
            'amount_cents' => $this->amount_cents,
            'due_date' => $this->due_date->toDateString(),
            'created_at' => $this->created_at->toIso8601String(),
            // whenLoaded(): reading $this->client directly would lazy-load it
            // (N+1 on lists) whenever the repository chose not to eager load it.
            'client' => ClientResource::make($this->whenLoaded('client')),
        ];
    }
}
```

## 9. Controller (thin, authorizes in one place)

**All authorization happens in the controller's `middleware()`**, with one
`can` entry per action. That gives you:

- **one place** to look, and a missing entry is easy to spot in review;
- it runs **after route model binding and before the Form Request**, so
  unauthorized users get a 403 before any validation;
- no split between Form Request `authorize()` and `Gate::authorize()`.

The controller's shape: **reads** call a repository or Query directly,
because there's no business logic to put in between. **Writes** call an
Action. Actions and repositories are method-injected, so the constructor
doesn't grow with every endpoint.

```php
namespace App\Http\Controllers\Api;

use App\Actions\Invoice\CreateInvoice;
use App\Actions\Invoice\DeleteInvoice;
use App\Actions\Invoice\UpdateInvoice;
use App\Filters\InvoiceFilter;
use App\Http\Controllers\Controller;
use App\Http\Requests\Invoice\StoreInvoiceRequest;
use App\Http\Requests\Invoice\UpdateInvoiceRequest;
use App\Http\Resources\InvoiceResource;
use App\Models\Invoice;
use App\Repositories\InvoiceRepository;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Routing\Controllers\HasMiddleware;
use Illuminate\Routing\Controllers\Middleware;

class InvoiceController extends Controller implements HasMiddleware
{
    public static function middleware(): array
    {
        return [
            new Middleware('can:viewAny,'.Invoice::class, only: ['index']),
            new Middleware('can:create,'.Invoice::class, only: ['store']),
            new Middleware('can:view,invoice', only: ['show']),
            new Middleware('can:update,invoice', only: ['update']),
            new Middleware('can:delete,invoice', only: ['destroy']),
        ];
    }

    public function index(Request $request, InvoiceRepository $invoices): JsonResponse
    {
        $page = $invoices->paginateFor(
            $request->user(),
            new InvoiceFilter($request->query()),
            $request->integer('per_page') ?: null,
        );

        return $this->paginatedResponse($page, InvoiceResource::class);
    }

    public function show(Invoice $invoice): JsonResponse
    {
        return $this->successResponse(new InvoiceResource($invoice));
    }

    public function store(StoreInvoiceRequest $request, CreateInvoice $createInvoice): JsonResponse
    {
        $invoice = $createInvoice->handle($request->user(), $request->toData());

        return $this->successResponse(new InvoiceResource($invoice), 'Invoice created.', 201);
    }

    public function update(UpdateInvoiceRequest $request, Invoice $invoice, UpdateInvoice $updateInvoice): JsonResponse
    {
        $invoice = $updateInvoice->handle($invoice, $request->validated());

        return $this->successResponse(new InvoiceResource($invoice), 'Invoice updated.');
    }

    public function destroy(Invoice $invoice, DeleteInvoice $deleteInvoice): JsonResponse
    {
        $deleteInvoice->handle($invoice);

        return $this->successResponse(message: 'Invoice deleted.');
    }
}
```

Route model binding is the one sanctioned place where a controller triggers
a query directly. `successResponse()` and `paginatedResponse()` come from
the base `Controller` through the `ApiResponser` trait
(`templates/http-envelope.md`).

For a custom action (`POST /invoices/{invoice}/send`), add a Policy method
and a matching `can` entry. A single-action controller with `__invoke` works
the same way.

## 10. Routes

In `routes/api.php`. On a fresh Laravel 11+ app, run `php artisan install:api` first.

```php
use App\Http\Controllers\Api\InvoiceController;
use Illuminate\Support\Facades\Route;

Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('invoices', InvoiceController::class);
});
```

## 11. Config file for tunable values

Lives in `config/invoices.php`. Any number or string that could differ
between environments, or that more than one class reads, belongs here:

```php
return [
    'default_per_page' => (int) env('INVOICES_DEFAULT_PER_PAGE', 15),
    'max_per_page' => (int) env('INVOICES_MAX_PER_PAGE', 100),
    'cache_ttl_minutes' => (int) env('INVOICES_CACHE_TTL_MINUTES', 30),
    'log_channel' => env('INVOICES_LOG_CHANNEL', 'stack'),
    'frontend_url' => env('INVOICES_FRONTEND_URL', env('APP_URL')),
];
```

If the project already has a cross-feature file (for example `config/api.php`
holding page-size caps for every endpoint), add the values there instead of
creating a near-duplicate per-feature file.

## 12. Optional: repository interface

Add an interface **only when a second implementation actually exists or is
planned**. Examples: data that lives in an external API in one environment
and in the database in another, or a swappable search backend. "Easier to
mock" isn't a reason. Test against the real database instead
(`templates/testing.md`).

When it's warranted:

```php
namespace App\Repositories\Contracts;

interface ProductCatalog
{
    public function findBySku(string $sku): ?ProductData;
}
```

```php
// AppServiceProvider::register()
$this->app->bind(ProductCatalog::class, config('catalog.driver') === 'erp'
    ? ErpProductCatalog::class
    : EloquentProductCatalog::class);
```

Callers type-hint the interface. If the project already uses interfaces for
every repository, keep doing so for consistency, as Step 0 in SKILL.md
says. Don't strip them out unasked.
