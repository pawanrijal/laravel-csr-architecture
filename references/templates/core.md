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

1. Migration + Model
2. Enum for status/type values
3. Repository interface
4. Repository (Eloquent implementation)
5. Service provider binding
6. Data Transfer Object (DTO)
7. Service
8. Policy
9. Form Requests
10. API Resource
11. Controller (thin)
12. Routes
13. Config file for tunable values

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

            // Lists are always scoped to a user, so index (user_id, <filter/sort column>).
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

```php
namespace App\Models;

use App\Enums\InvoiceStatus;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Invoice extends Model
{
    use HasFactory;

    public const REFUND_WINDOW_DAYS = 14;

    protected $fillable = ['user_id', 'client_id', 'status', 'amount_cents', 'due_date'];

    protected function casts(): array
    {
        return [
            'status' => InvoiceStatus::class,
            'due_date' => 'date',
        ];
    }

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }

    public function client(): BelongsTo
    {
        return $this->belongsTo(Client::class);
    }
}
```

`user_id` is fillable because the Service sets it from the authenticated
user. It never comes from client input, since only `$request->validated()`
reaches the DTO and `user_id` isn't in the rules. Never pass
`$request->all()` to `create()`.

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

## 3. Repository interface

```php
namespace App\Repositories\Interfaces;

use App\Filters\QueryFilter;
use App\Models\Invoice;
use Illuminate\Contracts\Pagination\LengthAwarePaginator;

interface InvoiceRepositoryInterface
{
    public function findById(int $id): ?Invoice;

    public function paginateForUser(int $userId, QueryFilter $filter, ?int $perPage = null): LengthAwarePaginator;

    public function create(array $data): Invoice;

    public function update(Invoice $invoice, array $data): Invoice;

    public function delete(Invoice $invoice): bool;
}
```

## 4. Repository (Eloquent implementation)

```php
namespace App\Repositories\Eloquent;

use App\Filters\QueryFilter;
use App\Models\Invoice;
use App\Repositories\Interfaces\InvoiceRepositoryInterface;
use Illuminate\Contracts\Pagination\LengthAwarePaginator;

class InvoiceRepository implements InvoiceRepositoryInterface
{
    public function findById(int $id): ?Invoice
    {
        return Invoice::query()->find($id);
    }

    public function paginateForUser(int $userId, QueryFilter $filter, ?int $perPage = null): LengthAwarePaginator
    {
        $max = (int) config('invoices.max_per_page');
        $perPage = $perPage > 0 ? min($perPage, $max) : (int) config('invoices.default_per_page');

        // Eager load what InvoiceResource reads, so a page of invoices isn't N+1.
        $query = Invoice::query()->with('client')->where('user_id', $userId);

        return $filter->apply($query)->paginate($perPage);
    }

    public function create(array $data): Invoice
    {
        return Invoice::query()->create($data);
    }

    public function update(Invoice $invoice, array $data): Invoice
    {
        $invoice->update($data);

        return $invoice->fresh();
    }

    public function delete(Invoice $invoice): bool
    {
        return (bool) $invoice->delete();
    }
}
```

## 5. Service provider binding

```php
namespace App\Providers;

use App\Repositories\Eloquent\InvoiceRepository;
use App\Repositories\Interfaces\InvoiceRepositoryInterface;
use Illuminate\Support\ServiceProvider;

class RepositoryServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        // One bind() per repository.
        $this->app->bind(InvoiceRepositoryInterface::class, InvoiceRepository::class);
    }
}
```

Register it in `bootstrap/providers.php`:

```php
use App\Providers\AppServiceProvider;
use App\Providers\RepositoryServiceProvider;

return [
    AppServiceProvider::class,
    RepositoryServiceProvider::class,
];
```

## 6. Data Transfer Object (DTO)

Store and Update share one DTO. `toArray()` returns only the keys that were
actually in the validated input, so a partial update (`sometimes` rules)
never overwrites untouched columns with `null`.

```php
namespace App\DataTransferObjects;

readonly class InvoiceData
{
    /**
     * @param  list<string>|null  $provided  validated keys present in the input; null means "all fields"
     */
    public function __construct(
        public ?int $clientId = null,
        public ?int $amountCents = null,
        public ?string $dueDate = null,
        private ?array $provided = null,
    ) {}

    public static function fromRequest(array $validated): self
    {
        return new self(
            clientId: isset($validated['client_id']) ? (int) $validated['client_id'] : null,
            amountCents: isset($validated['amount_cents']) ? (int) $validated['amount_cents'] : null,
            dueDate: $validated['due_date'] ?? null,
            provided: array_keys($validated),
        );
    }

    public function toArray(): array
    {
        $attributes = [
            'client_id' => $this->clientId,
            'amount_cents' => $this->amountCents,
            'due_date' => $this->dueDate,
        ];

        return $this->provided === null
            ? $attributes
            : array_intersect_key($attributes, array_flip($this->provided));
    }
}
```

Split into two DTOs only if the Store and Update shapes really differ.

## 7. Service

Each method below performs a single write, so none is wrapped in a
transaction. For a multi-write method (`DB::transaction()` plus events
dispatched after commit), see `templates/async.md` §5.

```php
namespace App\Services;

use App\DataTransferObjects\InvoiceData;
use App\Enums\InvoiceStatus;
use App\Filters\InvoiceFilter;
use App\Models\Invoice;
use App\Repositories\Interfaces\InvoiceRepositoryInterface;
use Illuminate\Contracts\Pagination\LengthAwarePaginator;

class InvoiceService
{
    public function __construct(
        private readonly InvoiceRepositoryInterface $invoices,
    ) {}

    public function list(int $userId, InvoiceFilter $filter, ?int $perPage): LengthAwarePaginator
    {
        return $this->invoices->paginateForUser($userId, $filter, $perPage);
    }

    public function createInvoice(int $userId, InvoiceData $data): Invoice
    {
        return $this->invoices->create([
            ...$data->toArray(),
            'user_id' => $userId,
            'status' => InvoiceStatus::Draft,
        ]);
    }

    public function updateInvoice(Invoice $invoice, InvoiceData $data): Invoice
    {
        return $this->invoices->update($invoice, $data->toArray());
    }

    public function deleteInvoice(Invoice $invoice): bool
    {
        return $this->invoices->delete($invoice);
    }
}
```

## 8. Policy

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
        return true; // index is scoped to the user's own invoices in the repository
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

## 9. Form Requests

`authorize()` is a one-line `can()` call into the Policy.

```php
namespace App\Http\Requests\Invoice;

use App\Models\Invoice;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class StoreInvoiceRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', Invoice::class);
    }

    public function rules(): array
    {
        return [
            'client_id' => ['required', 'integer', Rule::exists('clients', 'id')->where('user_id', $this->user()->id)],
            'amount_cents' => ['required', 'integer', 'min:0'],
            'due_date' => ['required', 'date', 'after:today'],
        ];
    }
}
```

```php
namespace App\Http\Requests\Invoice;

use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class UpdateInvoiceRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('update', $this->route('invoice'));
    }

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

## 10. API Resource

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

## 11. Controller (thin)

Every action authorizes: write actions through their Form Request, and
read/delete actions through `Gate::authorize()`. (Laravel 11's base controller
doesn't include `AuthorizesRequests`, so `$this->authorize()` isn't available
unless the project adds that trait.)

Route model binding is the one sanctioned place where a controller triggers
a query directly. Any further loading goes through the Service.

```php
namespace App\Http\Controllers\Api;

use App\DataTransferObjects\InvoiceData;
use App\Filters\InvoiceFilter;
use App\Http\Controllers\Controller;
use App\Http\Requests\Invoice\StoreInvoiceRequest;
use App\Http\Requests\Invoice\UpdateInvoiceRequest;
use App\Http\Resources\InvoiceResource;
use App\Models\Invoice;
use App\Services\InvoiceService;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;

class InvoiceController extends Controller
{
    public function __construct(private readonly InvoiceService $invoiceService) {}

    public function index(Request $request): JsonResponse
    {
        Gate::authorize('viewAny', Invoice::class);

        $invoices = $this->invoiceService->list(
            $request->user()->id,
            new InvoiceFilter($request->query()),
            $request->integer('per_page') ?: null,
        );

        return $this->paginatedResponse($invoices, InvoiceResource::class);
    }

    public function show(Invoice $invoice): JsonResponse
    {
        Gate::authorize('view', $invoice);

        return $this->successResponse(new InvoiceResource($invoice));
    }

    public function store(StoreInvoiceRequest $request): JsonResponse
    {
        $invoice = $this->invoiceService->createInvoice(
            $request->user()->id,
            InvoiceData::fromRequest($request->validated()),
        );

        return $this->successResponse(new InvoiceResource($invoice), 'Invoice created.', 201);
    }

    public function update(UpdateInvoiceRequest $request, Invoice $invoice): JsonResponse
    {
        $invoice = $this->invoiceService->updateInvoice(
            $invoice,
            InvoiceData::fromRequest($request->validated()),
        );

        return $this->successResponse(new InvoiceResource($invoice), 'Invoice updated.');
    }

    public function destroy(Invoice $invoice): JsonResponse
    {
        Gate::authorize('delete', $invoice);

        $this->invoiceService->deleteInvoice($invoice);

        return $this->successResponse(message: 'Invoice deleted.');
    }
}
```

`successResponse()` and `paginatedResponse()` come from the base
`Controller` through the `ApiResponser` trait (`templates/http-envelope.md`).

## 12. Routes

In `routes/api.php`. On a fresh Laravel 11+ app, run `php artisan install:api` first.

```php
use App\Http\Controllers\Api\InvoiceController;
use Illuminate\Support\Facades\Route;

Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('invoices', InvoiceController::class);
});
```

## 13. Config file for tunable values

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
