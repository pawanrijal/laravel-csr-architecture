# Templates: Controller-Service-Repository Layers

Copy-ready boilerplate for each layer. Replace `Invoice`/`invoice` with the
actual feature/model name. Adjust field names, validation rules, and business
logic to the real feature.

Every snippet follows the project's code style: classes are imported via
`use` in the header (never referenced with a leading `\` inline), no file
starts with a comment restating its own path, comments only appear where
something would otherwise be non-obvious, and no literal with business
meaning is typed inline where an Enum, config value, or constant belongs.

**Contents**

1. Repository Interface — `app/Repositories/Interfaces/{Feature}RepositoryInterface.php`
2. Repository (Eloquent implementation) — `app/Repositories/Eloquent/{Feature}Repository.php`
3. Service provider binding — `app/Providers/RepositoryServiceProvider.php`
4. Data Transfer Object (DTO) — `app/DataTransferObjects/{Feature}Data.php`
5. Enum for status/type values — `app/Enums/{Feature}Status.php`
6. Service — `app/Services/{Feature}Service.php`
7. Policy — `app/Policies/{Feature}Policy.php`
8. Form Requests — `app/Http/Requests/{Feature}/Store{Feature}Request.php` + `Update...`
9. API Resource — `app/Http/Resources/{Feature}Resource.php`
10. Controller (thin) — `app/Http/Controllers/Api/{Feature}Controller.php`
11. Domain-specific exception — `app/Exceptions/{Name}Exception.php`
12. Event — `app/Events/{PastTenseEvent}.php`
13. Listener — `app/Listeners/{OneSideEffect}.php`
14. Notification — `app/Notifications/{Name}Notification.php`
15. Queued Job — `app/Jobs/{HeavyTask}.php`
16. Dispatching events/notifications/jobs from a Service
17. Query/Filter object for list endpoints — `app/Filters/QueryFilter.php` + `{Feature}Filter.php`
18. Standardized API response envelope (incl. pagination) — `app/Http/Controllers/Concerns/ApiResponser.php` + base `Controller.php`
19. Config file for tunable values — `config/{feature}.php`
20. Caching in the repository
21. Structured logging (service + job failure)
22. Testing a Service with a mocked repository (Pest)
23. Asserting events/notifications/jobs were dispatched (Pest)
24. Model Factory with named states — `database/factories/{Feature}Factory.php`
25. Architecture tests (Pest arch plugin) — `tests/Architecture/ArchitectureTest.php`

## 1. Repository Interface

```php
namespace App\Repositories\Interfaces;

use App\Models\Invoice;
use Illuminate\Support\Collection;

interface InvoiceRepositoryInterface
{
    public function findById(int $id): ?Invoice;

    public function allForUser(int $userId): Collection;

    public function create(array $data): Invoice;

    public function update(Invoice $invoice, array $data): Invoice;

    public function delete(Invoice $invoice): bool;
}
```

## 2. Repository (Eloquent implementation)

```php
namespace App\Repositories\Eloquent;

use App\Models\Invoice;
use App\Repositories\Interfaces\InvoiceRepositoryInterface;
use Illuminate\Support\Collection;

class InvoiceRepository implements InvoiceRepositoryInterface
{
    public function findById(int $id): ?Invoice
    {
        return Invoice::find($id);
    }

    public function allForUser(int $userId): Collection
    {
        // Eager load the relationships InvoiceResource/downstream code
        // touches, to avoid N+1 queries when this is used for a list.
        return Invoice::with('client')->where('user_id', $userId)->latest()->get();
    }

    public function create(array $data): Invoice
    {
        return Invoice::create($data);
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

## 3. Service provider binding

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

        // Add one bind() line per repository added to the project.
    }
}
```

Register in `bootstrap/providers.php` (Laravel 11+):

```php
use App\Providers\RepositoryServiceProvider;

return [
    // ...
    RepositoryServiceProvider::class,
];
```

## 4. Data Transfer Object (DTO)

Passed between Controller and Service instead of a raw array, so the
Service's signature says exactly what it needs:

```php
namespace App\DataTransferObjects;

readonly class InvoiceData
{
    public function __construct(
        public string $clientName,
        public float $amount,
        public string $dueDate,
    ) {}

    public static function fromRequest(array $validated): self
    {
        return new self(
            clientName: $validated['client_name'],
            amount: $validated['amount'],
            dueDate: $validated['due_date'],
        );
    }

    public function toArray(): array
    {
        return [
            'client_name' => $this->clientName,
            'amount' => $this->amount,
            'due_date' => $this->dueDate,
        ];
    }
}
```

Store and Update usually share this one DTO — make fields nullable if an
update payload is partial, rather than creating a near-duplicate class.

## 5. Enum for status/type values

Any fixed set of values with business meaning — a status, a type, a role —
is a backed enum, never a bare string compared against a literal wherever
the check happens:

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

Cast it on the Model so it's always an `InvoiceStatus` instance, never a raw
string, once it leaves the database:

```php
// In the Invoice model
protected function casts(): array
{
    return [
        'status' => InvoiceStatus::class,
    ];
}
```

## 6. Service

```php
namespace App\Services;

use App\DataTransferObjects\InvoiceData;
use App\Enums\InvoiceStatus;
use App\Models\Invoice;
use App\Repositories\Interfaces\InvoiceRepositoryInterface;
use Illuminate\Support\Facades\DB;

class InvoiceService
{
    public function __construct(
        private readonly InvoiceRepositoryInterface $invoices,
    ) {}

    public function createInvoice(int $userId, InvoiceData $data): Invoice
    {
        return DB::transaction(function () use ($userId, $data) {
            // Business rules go here, e.g. computing totals, checking limits.
            return $this->invoices->create([
                ...$data->toArray(),
                'user_id' => $userId,
                'status' => InvoiceStatus::Draft,
            ]);
        });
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

## 7. Policy

Authorization rules live here, not inline in a Form Request. Laravel
auto-discovers `InvoicePolicy` for the `Invoice` model with no manual
registration needed.

```php
namespace App\Policies;

use App\Enums\InvoiceStatus;
use App\Models\Invoice;
use App\Models\User;

class InvoicePolicy
{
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

## 8. Form Requests

`authorize()` is a one-line `can()` call into the Policy above — the rule
itself isn't repeated here.

```php
namespace App\Http\Requests\Invoice;

use App\Models\Invoice;
use Illuminate\Foundation\Http\FormRequest;

class StoreInvoiceRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', Invoice::class);
    }

    public function rules(): array
    {
        return [
            'client_name' => ['required', 'string', 'max:255'],
            'amount' => ['required', 'numeric', 'min:0'],
            'due_date' => ['required', 'date', 'after:today'],
        ];
    }
}
```

```php
namespace App\Http\Requests\Invoice;

use Illuminate\Foundation\Http\FormRequest;

class UpdateInvoiceRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('update', $this->route('invoice'));
    }

    public function rules(): array
    {
        return [
            'client_name' => ['sometimes', 'string', 'max:255'],
            'amount' => ['sometimes', 'numeric', 'min:0'],
            'due_date' => ['sometimes', 'date', 'after:today'],
        ];
    }
}
```

## 9. API Resource

```php
namespace App\Http\Resources;

use App\Http\Resources\ClientResource;
use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class InvoiceResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'client_name' => $this->client_name,
            'status' => $this->status->value,
            'amount' => $this->amount,
            'due_date' => $this->due_date->toDateString(),
            'created_at' => $this->created_at->toIso8601String(),
            // whenLoaded() reads the relationship only if it was actually
            // eager loaded upstream — accessing $this->client directly would
            // silently trigger a lazy load (and an N+1) when it wasn't.
            'client' => new ClientResource($this->whenLoaded('client')),
        ];
    }
}
```

## 10. Controller (thin)

```php
namespace App\Http\Controllers\Api;

use App\DataTransferObjects\InvoiceData;
use App\Http\Controllers\Controller;
use App\Http\Requests\Invoice\StoreInvoiceRequest;
use App\Http\Requests\Invoice\UpdateInvoiceRequest;
use App\Http\Resources\InvoiceResource;
use App\Models\Invoice;
use App\Services\InvoiceService;
use Illuminate\Http\JsonResponse;

class InvoiceController extends Controller
{
    public function __construct(private readonly InvoiceService $invoiceService) {}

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
        $this->invoiceService->deleteInvoice($invoice);

        return $this->successResponse(message: 'Invoice deleted.');
    }
}
```

`Controller` here is the project's base controller (see template 18) — it
already brings in `successResponse()`/`errorResponse()`/`paginatedResponse()`
via the `ApiResponser` trait, so no extra import is needed for them.

## 11. Domain-specific exception (only when a real business rule needs it)

```php
namespace App\Exceptions;

use App\Http\Controllers\Controller;
use Exception;
use Illuminate\Http\JsonResponse;

class InsufficientStockException extends Exception
{
    public function render(): JsonResponse
    {
        // Renders through the same envelope as everything else, with a
        // machine-readable code an API consumer can branch on.
        return app(Controller::class)->errorResponse($this->getMessage(), 422, errorCode: 'INSUFFICIENT_STOCK');
    }
}
```

Thrown from a Service, e.g. `throw new InsufficientStockException("Not enough stock for SKU {$sku}.");`
— never from a controller.

## 12. Event

```php
namespace App\Events;

use App\Models\Invoice;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class InvoicePaid
{
    use Dispatchable, SerializesModels;

    public function __construct(public readonly Invoice $invoice) {}
}
```

## 13. Listener (queued — one side-effect per listener)

```php
namespace App\Listeners;

use App\Events\InvoicePaid;
use App\Services\AccountingService;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;

class NotifyAccountingOfPayment implements ShouldQueue
{
    use InteractsWithQueue;

    public function __construct(private readonly AccountingService $accounting) {}

    public function handle(InvoicePaid $event): void
    {
        // Keep this thin — the real logic lives in the Service, so it's
        // testable without touching the queue.
        $this->accounting->recordPayment($event->invoice);
    }
}
```

Register in `app/Providers/EventServiceProvider.php` (or via `Event::listen`
in Laravel 11+ if not using the provider):

```php
use App\Events\InvoicePaid;
use App\Listeners\NotifyAccountingOfPayment;
use App\Listeners\UpdateInvoiceStats;

protected $listen = [
    InvoicePaid::class => [
        NotifyAccountingOfPayment::class,
        UpdateInvoiceStats::class, // separate listener, separate side-effect
    ],
];
```

## 14. Notification (queued, multi-channel)

```php
namespace App\Notifications;

use App\Models\Invoice;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Messages\MailMessage;
use Illuminate\Notifications\Notification;

class InvoiceOverdueNotification extends Notification implements ShouldQueue
{
    use Queueable;

    public function __construct(private readonly Invoice $invoice) {}

    public function via(object $notifiable): array
    {
        return ['mail', 'database'];
    }

    public function toMail(object $notifiable): MailMessage
    {
        return (new MailMessage)
            ->subject("Invoice #{$this->invoice->id} is overdue")
            ->line("Your invoice for {$this->invoice->amount} is now overdue.")
            ->action('View Invoice', url("/invoices/{$this->invoice->id}"));
    }

    public function toDatabase(object $notifiable): array
    {
        return ['invoice_id' => $this->invoice->id, 'amount' => $this->invoice->amount];
    }
}
```

## 15. Queued Job (heavy processing)

```php
namespace App\Jobs;

use App\Models\Invoice;
use App\Services\InvoicePdfService;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;

class GenerateInvoicePdf implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public int $tries = 3;
    public int $backoff = 30; // seconds between retries

    public function __construct(public readonly Invoice $invoice) {}

    public function handle(InvoicePdfService $pdfService): void
    {
        // Thin — the real generation logic lives in the Service, so it's
        // testable without touching the queue.
        $pdfService->generateAndStore($this->invoice);
    }
}
```

## 16. Dispatching events, notifications, and jobs from a Service

```php
namespace App\Services;

use App\Enums\InvoiceStatus;
use App\Events\InvoicePaid;
use App\Jobs\GenerateInvoicePdf;
use App\Models\Invoice;
use App\Notifications\InvoiceOverdueNotification;
use App\Repositories\Interfaces\InvoiceRepositoryInterface;

class InvoiceService
{
    public function __construct(private readonly InvoiceRepositoryInterface $invoices) {}

    public function markAsPaid(Invoice $invoice): Invoice
    {
        $invoice = $this->invoices->update($invoice, ['status' => InvoiceStatus::Paid]);

        // Dispatched from the Service, not the Controller — the Controller
        // shouldn't know this side-effect exists.
        event(new InvoicePaid($invoice));

        return $invoice;
    }

    public function generatePdf(Invoice $invoice): void
    {
        // Heavy/slow work — queued, doesn't block the request.
        GenerateInvoicePdf::dispatch($invoice);
    }

    public function notifyOverdue(Invoice $invoice): void
    {
        $invoice->user->notify(new InvoiceOverdueNotification($invoice));
    }
}
```

## 17. Query/Filter object for list endpoints

Every column a Filter method queries or sorts on (`status`, `client_name`
below) needs a database index — add it in the migration alongside the
column, or in a follow-up migration if the column already exists.

Base class — put allowed-filter dispatch logic here once, reuse for every model:

```php
namespace App\Filters;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Http\Request;

abstract class QueryFilter
{
    protected Builder $builder;

    public function __construct(protected Request $request) {}

    public function apply(Builder $builder): Builder
    {
        $this->builder = $builder;

        foreach ($this->request->all() as $param => $value) {
            if (method_exists($this, $param)) {
                $this->$param($value);
            }
        }

        return $this->builder;
    }
}
```

(Simplify/adjust to the project's actual base — the key idea is: one method
per query param, unknown params ignored, no growing `if` chain in the repo.)

```php
namespace App\Filters;

class InvoiceFilter extends QueryFilter
{
    public function status(string $value): void
    {
        $this->builder->where('status', $value);
    }

    public function client(string $value): void
    {
        $this->builder->where('client_name', 'like', "%{$value}%");
    }

    public function sort(string $value): void
    {
        $direction = str_starts_with($value, '-') ? 'desc' : 'asc';
        $column = ltrim($value, '-');

        $this->builder->orderBy($column, $direction);
    }
}
```

Repository usage — eager load whatever the Resource needs, and cap
`per_page` from config rather than a bare literal so it can be tuned without
a deploy:

```php
public function paginate(QueryFilter $filter, ?int $perPage = null): LengthAwarePaginator
{
    $perPage = min($perPage ?? config('invoices.default_per_page'), config('invoices.max_per_page'));

    return $filter->apply(Invoice::with('client')->getQuery())->paginate($perPage);
}
```

Controller usage — only builds the filter, doesn't know the param names:

```php
public function index(Request $request): JsonResponse
{
    $invoices = $this->invoiceService->list(new InvoiceFilter($request), $request->integer('per_page'));

    return $this->paginatedResponse($invoices, InvoiceResource::class);
}
```

## 18. Standardized API response envelope (including pagination)

Trait with the response builders, used by the base Controller:

```php
namespace App\Http\Controllers\Concerns;

use Illuminate\Http\JsonResponse;
use Illuminate\Http\Resources\Json\JsonResource;
use Illuminate\Pagination\LengthAwarePaginator;

trait ApiResponser
{
    protected function successResponse(mixed $data = null, string $message = 'OK', int $code = 200): JsonResponse
    {
        return response()->json([
            'success' => true,
            'message' => $message,
            'data' => $data,
        ], $code);
    }

    protected function errorResponse(string $message, int $code = 400, mixed $errors = null, ?string $errorCode = null): JsonResponse
    {
        return response()->json([
            'success' => false,
            'message' => $message,
            'code' => $errorCode,
            'errors' => $errors,
        ], $code);
    }

    /**
     * @param class-string<JsonResource> $resourceClass
     */
    protected function paginatedResponse(LengthAwarePaginator $paginator, string $resourceClass, string $message = 'OK'): JsonResponse
    {
        return response()->json([
            'success' => true,
            'message' => $message,
            'data' => $resourceClass::collection($paginator->items()),
            'meta' => [
                'current_page' => $paginator->currentPage(),
                'per_page' => $paginator->perPage(),
                'total' => $paginator->total(),
                'last_page' => $paginator->lastPage(),
            ],
        ]);
    }
}
```

Base Controller — every feature controller extends this, not
`Illuminate\Routing\Controller` directly:

```php
namespace App\Http\Controllers;

use App\Http\Controllers\Concerns\ApiResponser;
use Illuminate\Routing\Controller as BaseController;

class Controller extends BaseController
{
    use ApiResponser;
}
```

Wire common exception types to the same shape in one place (Laravel 11+
`bootstrap/app.php`). The handler runs outside a controller instance, so it
resolves the base `Controller` from the container to reuse `errorResponse()`
rather than duplicating the response shape:

```php
use App\Http\Controllers\Controller;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Illuminate\Foundation\Configuration\Exceptions;
use Illuminate\Validation\ValidationException;

->withExceptions(function (Exceptions $exceptions) {
    $exceptions->render(function (ValidationException $e) {
        return app(Controller::class)->errorResponse(
            'The given data was invalid.', 422, $e->errors(), 'VALIDATION_ERROR',
        );
    });

    $exceptions->render(function (ModelNotFoundException $e) {
        return app(Controller::class)->errorResponse('Resource not found.', 404, errorCode: 'NOT_FOUND');
    });

    $exceptions->render(function (AuthorizationException $e) {
        return app(Controller::class)->errorResponse('This action is unauthorized.', 403, errorCode: 'UNAUTHORIZED');
    });
})
```

## 19. Config file for tunable values

Any number or string that could reasonably differ between environments, or
that's referenced from more than one class, belongs in a config file rather
than typed as a literal wherever it's used:

```php
// config/invoices.php
return [
    'default_per_page' => env('INVOICES_DEFAULT_PER_PAGE', 15),
    'max_per_page' => env('INVOICES_MAX_PER_PAGE', 100),
    'cache_ttl_minutes' => env('INVOICES_CACHE_TTL_MINUTES', 30),
];
```

Read with `config('invoices.max_per_page')` — never repeat the number `100`
or `30` inline in the Repository, Filter, or Service. If the project already
has a general `config/api.php` for cross-feature values (page-size caps that
apply to every list endpoint, for instance), prefer adding to that over
creating a near-duplicate per-feature file.

## 20. Caching in the repository

```php
use Illuminate\Support\Facades\Cache;

public function findById(int $id): ?Invoice
{
    $ttl = now()->addMinutes(config('invoices.cache_ttl_minutes'));

    return Cache::remember("invoice:{$id}", $ttl, fn () => Invoice::find($id));
}

public function update(Invoice $invoice, array $data): Invoice
{
    $invoice->update($data);

    Cache::forget("invoice:{$invoice->id}");
    // If list results are cached too, prefer tags so they can be flushed together:
    // Cache::tags(['invoices'])->flush();

    return $invoice->fresh();
}
```

## 21. Structured logging

In a Service, after a meaningful business event:

```php
use Illuminate\Support\Facades\Log;

Log::info('invoice.paid', [
    'invoice_id' => $invoice->id,
    'user_id' => $userId,
]);
```

On a Job that does meaningful work, so a background failure is still visible:

```php
use Illuminate\Support\Facades\Log;
use Throwable;

public function failed(Throwable $exception): void
{
    Log::channel('jobs')->error('invoice.pdf_generation_failed', [
        'invoice_id' => $this->invoice->id,
        'error' => $exception->getMessage(),
    ]);
}
```

## 22. Testing a Service with a mocked repository (Pest)

Use this pattern for features where the business logic is worth covering
directly, without going through HTTP:

```php
use App\DataTransferObjects\InvoiceData;
use App\Models\Invoice;
use App\Repositories\Interfaces\InvoiceRepositoryInterface;
use App\Services\InvoiceService;

it('creates an invoice tied to the given user', function () {
    $repository = Mockery::mock(InvoiceRepositoryInterface::class);
    $repository->shouldReceive('create')
        ->once()
        ->withArgs(fn (array $data) => $data['user_id'] === 42)
        ->andReturn(new Invoice(['user_id' => 42, 'amount' => 100]));

    $service = new InvoiceService($repository);
    $data = new InvoiceData(clientName: 'Acme', amount: 100, dueDate: '2026-09-01');

    $invoice = $service->createInvoice(42, $data);

    expect($invoice->user_id)->toBe(42);
});
```

For the "happy path" and key failure cases, pair this with a Feature test that
hits the actual endpoint (`postJson('/api/invoices', [...])`) and asserts on
status code + response shape via the Resource.

## 23. Asserting events, notifications, and jobs were dispatched (Pest)

Don't test the internals of a queued Job/Listener/Notification from the
Service test — just assert it was dispatched/sent, and test its own logic
separately.

```php
use App\Events\InvoicePaid;
use App\Jobs\GenerateInvoicePdf;
use App\Notifications\InvoiceOverdueNotification;
use Illuminate\Support\Facades\{Event, Queue, Notification};

it('fires InvoicePaid when an invoice is marked paid', function () {
    Event::fake();

    $service->markAsPaid($invoice);

    Event::assertDispatched(InvoicePaid::class);
});

it('queues PDF generation instead of running it inline', function () {
    Queue::fake();

    $service->generatePdf($invoice);

    Queue::assertPushed(GenerateInvoicePdf::class);
});

it('notifies the user their invoice is overdue', function () {
    Notification::fake();

    $service->notifyOverdue($invoice);

    Notification::assertSentTo($invoice->user, InvoiceOverdueNotification::class);
});
```

## 24. Model Factory with named states

Gives Service/Feature tests concise, reusable test data instead of building
models field-by-field inline in every test:

```php
namespace Database\Factories;

use App\Enums\InvoiceStatus;
use Illuminate\Database\Eloquent\Factories\Factory;

class InvoiceFactory extends Factory
{
    public function definition(): array
    {
        return [
            'client_name' => fake()->company(),
            'amount' => fake()->randomFloat(2, 50, 5000),
            'due_date' => fake()->dateTimeBetween('now', '+30 days'),
            'status' => InvoiceStatus::Draft,
        ];
    }

    public function paid(): static
    {
        return $this->state(fn () => ['status' => InvoiceStatus::Paid]);
    }

    public function overdue(): static
    {
        return $this->state(fn () => [
            'status' => InvoiceStatus::Overdue,
            'due_date' => fake()->dateTimeBetween('-30 days', '-1 day'),
        ]);
    }
}
```

Usage in a test: `Invoice::factory()->overdue()->create();`

## 25. Architecture tests (Pest arch plugin)

Asserts the layer boundaries this whole skill defines, so a violation fails
CI instead of only being caught at review time:

```php
arch('controllers do not touch Eloquent or the DB facade directly')
    ->expect('App\Http\Controllers')
    ->not->toUse(['Illuminate\Database\Eloquent\Model', 'Illuminate\Support\Facades\DB']);

arch('services do not know about HTTP')
    ->expect('App\Services')
    ->not->toUse(['Illuminate\Http\Request', 'Illuminate\Http\JsonResponse']);

arch('every Eloquent repository implements its interface')
    ->expect('App\Repositories\Eloquent')
    ->toImplement('App\Repositories\Interfaces');

arch('repositories do not dispatch events or notifications')
    ->expect('App\Repositories')
    ->not->toUse(['Illuminate\Support\Facades\Event', 'Illuminate\Support\Facades\Notification']);
```

Adjust the namespaces to match the project's actual structure. Add a new
`arch()` assertion whenever this skill's review checklist catches the same
violation more than once — that's a sign it's worth enforcing structurally
rather than relying on review alone.
