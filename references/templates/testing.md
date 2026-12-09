# Templates: tests (Pest)

Match the project: if `tests/` uses PHPUnit classes, translate these.

**Contents**

1. Pest setup note
2. Factory with named states
3. Action test (real database)
4. Feature test: happy path + main failures
5. Asserting events / jobs / notifications
6. Architecture tests

## 1. Pest setup note

Laravel's default `tests/Pest.php` only boots the framework for `Feature/`.
Any test that touches facades (`DB::transaction`, `Event::fake`, `config()`),
the container, or the database must boot Laravel. Either put the test in
`Feature/`, or extend the binding:

```php
pest()->extend(Tests\TestCase::class)->in('Feature', 'Architecture');
```

## 2. Factory with named states

```php
namespace Database\Factories;

use App\Enums\InvoiceStatus;
use App\Models\Client;
use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;

class InvoiceFactory extends Factory
{
    public function definition(): array
    {
        return [
            'user_id' => User::factory(),
            'client_id' => Client::factory(),
            'amount_cents' => fake()->numberBetween(5_000, 500_000),
            'due_date' => fake()->dateTimeBetween('+1 day', '+30 days'),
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

Usage: `Invoice::factory()->for($user)->overdue()->create();`

## 3. Action test (real database)

Test business rules by calling the Action against a real (SQLite or test)
database with `RefreshDatabase`. It's nearly as fast as mocking, and it
tests behaviour (what ended up in the database) rather than which methods
were called. Lives in `tests/Feature/Actions/`.

```php
use App\Actions\Invoice\UpdateInvoice;
use App\Enums\InvoiceStatus;
use App\Models\Invoice;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('moves an overdue invoice back to pending when its due date is pushed out', function () {
    $invoice = Invoice::factory()->overdue()->create();

    $updated = app(UpdateInvoice::class)->handle($invoice, [
        'due_date' => now()->addWeek()->toDateString(),
    ]);

    expect($updated->status)->toBe(InvoiceStatus::Pending)
        ->and($invoice->fresh()->status)->toBe(InvoiceStatus::Pending);
});

it('leaves omitted fields untouched on a partial update', function () {
    $invoice = Invoice::factory()->create(['amount_cents' => 10_000]);

    app(UpdateInvoice::class)->handle($invoice, ['due_date' => now()->addDays(3)->toDateString()]);

    expect($invoice->fresh()->amount_cents)->toBe(10_000);
});
```

Mock only true external boundaries (payment gateways, third-party HTTP),
using `Http::fake()` or a fake bound in the container. Don't mock your own
repositories.

## 4. Feature test

```php
use App\Models\Invoice;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('updates the amount of an unpaid invoice', function () {
    $user = User::factory()->create();
    $invoice = Invoice::factory()->for($user)->create();

    $this->actingAs($user)
        ->patchJson("/api/invoices/{$invoice->id}", ['amount_cents' => 12_345])
        ->assertOk()
        ->assertJsonPath('success', true)
        ->assertJsonPath('data.amount_cents', 12_345);
});

it('refuses to update a paid invoice', function () {
    $user = User::factory()->create();
    $invoice = Invoice::factory()->for($user)->paid()->create();

    $this->actingAs($user)
        ->patchJson("/api/invoices/{$invoice->id}", ['amount_cents' => 1])
        ->assertForbidden()
        ->assertJsonPath('code', 'FORBIDDEN');
});

it('rejects invalid input with the standard envelope', function () {
    $user = User::factory()->create();
    $invoice = Invoice::factory()->for($user)->create();

    $this->actingAs($user)
        ->patchJson("/api/invoices/{$invoice->id}", ['amount_cents' => -5])
        ->assertUnprocessable()
        ->assertJsonPath('code', 'VALIDATION_ERROR')
        ->assertJsonValidationErrors('amount_cents');
});

it("does not let a user delete someone else's invoice", function () {
    $invoice = Invoice::factory()->create();

    $this->actingAs(User::factory()->create())
        ->deleteJson("/api/invoices/{$invoice->id}")
        ->assertForbidden();
});

it("never lists another user's invoices", function () {
    $user = User::factory()->create();
    Invoice::factory()->for($user)->create();
    Invoice::factory()->create();

    $this->actingAs($user)
        ->getJson('/api/invoices')
        ->assertOk()
        ->assertJsonCount(1, 'data');
});

it('checks authorization before validation', function () {
    $invoice = Invoice::factory()->create();

    $this->actingAs(User::factory()->create())
        ->patchJson("/api/invoices/{$invoice->id}", ['amount_cents' => -5])
        ->assertForbidden(); // not 422
});
```

## 5. Asserting events / jobs / notifications

Assert that the side-effect was dispatched, and test its own logic separately.

```php
use App\Actions\Invoice\MarkInvoiceAsPaid;
use App\Actions\Invoice\NotifyInvoiceOverdue;
use App\Events\InvoicePaid;
use App\Jobs\GenerateInvoicePdf;
use App\Models\Invoice;
use App\Notifications\InvoiceOverdueNotification;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\Queue;

uses(RefreshDatabase::class);

it('fires InvoicePaid and queues the PDF when an invoice is paid', function () {
    Event::fake([InvoicePaid::class]);
    Queue::fake();
    $invoice = Invoice::factory()->create();

    app(MarkInvoiceAsPaid::class)->handle($invoice, 'ref-123');

    Event::assertDispatched(InvoicePaid::class);
    Queue::assertPushed(GenerateInvoicePdf::class);
});

it('notifies the owner when an invoice is overdue', function () {
    Notification::fake();
    $invoice = Invoice::factory()->overdue()->create();

    app(NotifyInvoiceOverdue::class)->handle($invoice);

    Notification::assertSentTo($invoice->user, InvoiceOverdueNotification::class);
});
```

## 6. Architecture tests

Lives in `tests/Architecture/ArchitectureTest.php`. `arch()` checks which
classes a namespace *imports*. It can't see `Invoice::where(...)` inside a
controller, because that only imports `App\Models\Invoice`. Treat these
tests as a safety net, not a replacement for review.

```php
use Illuminate\Routing\Controllers\HasMiddleware;

arch('controllers do not use the DB facade or query builders directly')
    ->expect('App\Http\Controllers')
    ->not->toUse([
        'Illuminate\Support\Facades\DB',
        'Illuminate\Database\Eloquent\Builder',
        'Illuminate\Database\Query\Builder',
    ]);

arch('API controllers declare their authorization middleware')
    ->expect('App\Http\Controllers\Api')
    ->classes()
    ->toImplement(HasMiddleware::class);

arch('actions, services, queries and repositories do not know about HTTP')
    ->expect(['App\Actions', 'App\Services', 'App\Queries', 'App\Repositories'])
    ->not->toUse([
        'Illuminate\Http\Request',
        'Illuminate\Http\JsonResponse',
        'Illuminate\Support\Facades\Request',
        'Illuminate\Support\Facades\Response',
    ]);

arch('actions are final and expose handle()')
    ->expect('App\Actions')
    ->classes()
    ->toBeFinal()
    ->toHaveMethod('handle');

arch('queries and repositories are read-only: no events, jobs or notifications')
    ->expect(['App\Queries', 'App\Repositories'])
    ->not->toUse([
        'Illuminate\Support\Facades\Event',
        'Illuminate\Support\Facades\Notification',
        'Illuminate\Support\Facades\Bus',
    ]);

arch('repositories are suffixed Repository')
    ->expect('App\Repositories')
    ->classes()
    ->toHaveSuffix('Repository');

arch('queries are suffixed Query')
    ->expect('App\Queries')
    ->classes()
    ->toHaveSuffix('Query');
```

Only if the project uses repository interfaces (`templates/core.md` §12),
add a binding check. `toImplement()` needs concrete interface names, not a
namespace, so check the container instead:

```php
it('binds every repository contract', function () {
    foreach (glob(app_path('Repositories/Contracts/*.php')) as $file) {
        $interface = 'App\\Repositories\\Contracts\\'.basename($file, '.php');

        expect(app($interface))->toBeInstanceOf($interface);
    }
});
```

Add a new `arch()` assertion whenever review catches the same violation
more than once.
