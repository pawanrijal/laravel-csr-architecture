# Templates: events, listeners, notifications, jobs, logging

**Contents**

1. Event (dispatched after commit)
2. Listener (queued, one side-effect)
3. Notification (queued, multi-channel)
4. Queued Job (with `failed()` logging)
5. Multi-write Action: transaction + side-effects after commit
6. Structured business-event logging

## 1. Event

`ShouldDispatchAfterCommit` holds the event until the surrounding database
transaction commits. Without it, a queued listener can run before the data
is committed, or run for a write that was later rolled back. If the event
isn't dispatched inside a transaction, it fires immediately.

```php
namespace App\Events;

use App\Models\Invoice;
use Illuminate\Contracts\Events\ShouldDispatchAfterCommit;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class InvoicePaid implements ShouldDispatchAfterCommit
{
    use Dispatchable, SerializesModels;

    public function __construct(public readonly Invoice $invoice) {}
}
```

## 2. Listener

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
        $this->accounting->recordPayment($event->invoice);
    }
}
```

Laravel 11+ discovers listeners automatically from their `handle()` type-hint
in `app/Listeners`. **Don't also register them manually**, or they run twice.
Register manually with `Event::listen()` in `AppServiceProvider::boot()` only
when a listener lives outside `app/Listeners`.

## 3. Notification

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
        $amount = number_format($this->invoice->amount_cents / 100, 2);

        return (new MailMessage)
            ->subject("Invoice #{$this->invoice->id} is overdue")
            ->line("Your invoice for {$amount} is now overdue.")
            ->action('View Invoice', config('invoices.frontend_url')."/invoices/{$this->invoice->id}");
    }

    public function toArray(object $notifiable): array
    {
        return ['invoice_id' => $this->invoice->id, 'amount_cents' => $this->invoice->amount_cents];
    }
}
```

## 4. Queued Job

Retries mean `handle()` can run more than once. Make it idempotent: check
existing state, rely on unique constraints, or implement `ShouldBeUnique`.

```php
namespace App\Jobs;

use App\Models\Invoice;
use App\Services\InvoicePdfService;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;
use Illuminate\Support\Facades\Log;
use Throwable;

class GenerateInvoicePdf implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public int $tries = 3;

    /** Seconds to wait before each retry. */
    public int $backoff = 30;

    public function __construct(public readonly Invoice $invoice) {}

    public function handle(InvoicePdfService $pdfService): void
    {
        $pdfService->generateAndStore($this->invoice);
    }

    public function failed(Throwable $exception): void
    {
        // Often the only visibility into a background failure.
        Log::channel(config('invoices.log_channel'))->error('invoice.pdf_generation_failed', [
            'invoice_id' => $this->invoice->id,
            'error' => $exception->getMessage(),
        ]);
    }
}
```

If retry counts must be tunable without a deploy, set `$this->tries` from
`config()` in the constructor instead of using the literal.

## 5. Multi-write Action

Two writes, so they go in one transaction. Side-effects are dispatched
**after commit**: the event through `ShouldDispatchAfterCommit`, the job
through `->afterCommit()`. Then nothing goes out for a payment that was
rolled back. The Action persists through the models it holds. It doesn't
need a repository for writes.

```php
namespace App\Actions\Invoice;

use App\Enums\InvoiceStatus;
use App\Events\InvoicePaid;
use App\Exceptions\InvoiceAlreadyPaidException;
use App\Jobs\GenerateInvoicePdf;
use App\Models\Invoice;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;

final class MarkInvoiceAsPaid
{
    public function handle(Invoice $invoice, string $reference): Invoice
    {
        if ($invoice->status === InvoiceStatus::Paid) {
            throw new InvoiceAlreadyPaidException("Invoice {$invoice->id} is already paid.");
        }

        $invoice = DB::transaction(function () use ($invoice, $reference) {
            $invoice->payments()->create([
                'amount_cents' => $invoice->amount_cents,
                'reference' => $reference,
            ]);

            $invoice->update(['status' => InvoiceStatus::Paid]);

            event(new InvoicePaid($invoice));
            GenerateInvoicePdf::dispatch($invoice)->afterCommit();

            return $invoice;
        });

        Log::info('invoice.paid', ['invoice_id' => $invoice->id, 'user_id' => $invoice->user_id]);

        return $invoice;
    }
}
```

`InvoiceAlreadyPaidException` extends `BusinessRuleException`
(`templates/http-envelope.md`) with code `INVOICE_ALREADY_PAID`. Add a
unique index on `payments.reference` too, because the status check alone
doesn't stop two concurrent requests.

A single-write side-effect Action:

```php
namespace App\Actions\Invoice;

use App\Models\Invoice;
use App\Notifications\InvoiceOverdueNotification;

final class NotifyInvoiceOverdue
{
    public function handle(Invoice $invoice): void
    {
        $invoice->user->notify((new InvoiceOverdueNotification($invoice))->afterCommit());
    }
}
```

Listeners, jobs and scheduled commands call these same Actions. Keep their
`handle()` methods to "unpack the payload, call the Action".

## 6. Structured logging

Use a dot-notation event name as the message and IDs/scalars as context.
Never log whole models or request bodies.

```php
use Illuminate\Support\Facades\Log;

Log::info('invoice.paid', [
    'invoice_id' => $invoice->id,
    'user_id' => $invoice->user_id,
]);
```

The channel named in `config('invoices.log_channel')` must exist in
`config/logging.php`. Otherwise Laravel falls back to an emergency logger.
