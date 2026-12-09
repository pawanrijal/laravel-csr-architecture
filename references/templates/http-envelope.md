# Templates: response envelope, error handling, domain exceptions

**Contents**

1. `ApiResponse`: the single place the envelope is built
2. `ApiResponser` trait + base Controller
3. Exception handler (`bootstrap/app.php`)
4. Domain-specific exceptions

The envelope is built by a standalone class, not by protected methods on the
controller. The exception handler and exception `render()` methods run
outside any controller instance, and they need to produce the same shape.

## 1. `ApiResponse`

```php
namespace App\Http\Responses;

use Illuminate\Contracts\Pagination\LengthAwarePaginator;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Resources\Json\JsonResource;

final class ApiResponse
{
    public static function success(mixed $data = null, string $message = 'OK', int $status = 200): JsonResponse
    {
        return response()->json([
            'success' => true,
            'message' => $message,
            'data' => $data,
        ], $status);
    }

    public static function error(string $message, int $status = 400, mixed $errors = null, ?string $errorCode = null): JsonResponse
    {
        return response()->json([
            'success' => false,
            'message' => $message,
            'code' => $errorCode,
            'errors' => $errors,
        ], $status);
    }

    /**
     * @param  class-string<JsonResource>  $resourceClass
     */
    public static function paginated(LengthAwarePaginator $paginator, string $resourceClass, string $message = 'OK'): JsonResponse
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

## 2. `ApiResponser` trait + base Controller

The trait gives controllers short `$this->...Response()` helpers that
delegate to `ApiResponse`:

```php
namespace App\Http\Controllers\Concerns;

use App\Http\Responses\ApiResponse;
use Illuminate\Contracts\Pagination\LengthAwarePaginator;
use Illuminate\Http\JsonResponse;

trait ApiResponser
{
    protected function successResponse(mixed $data = null, string $message = 'OK', int $status = 200): JsonResponse
    {
        return ApiResponse::success($data, $message, $status);
    }

    protected function errorResponse(string $message, int $status = 400, mixed $errors = null, ?string $errorCode = null): JsonResponse
    {
        return ApiResponse::error($message, $status, $errors, $errorCode);
    }

    protected function paginatedResponse(LengthAwarePaginator $paginator, string $resourceClass, string $message = 'OK'): JsonResponse
    {
        return ApiResponse::paginated($paginator, $resourceClass, $message);
    }
}
```

Laravel 11+'s default base controller is an empty abstract class. Add the trait to it:

```php
namespace App\Http\Controllers;

use App\Http\Controllers\Concerns\ApiResponser;

abstract class Controller
{
    use ApiResponser;
}
```

## 3. Exception handler

Laravel converts some exceptions **before** your render callbacks run:
`ModelNotFoundException` becomes `NotFoundHttpException`, and
`AuthorizationException` becomes `AccessDeniedHttpException`. Callbacks
type-hinted on the original classes never fire, so handle the converted ones.

Callbacks are tried in registration order and the first non-null response
wins. Register specific types first and the `Throwable` catch-all last.

```php
use App\Http\Responses\ApiResponse;
use Illuminate\Auth\AuthenticationException;
use Illuminate\Foundation\Configuration\Exceptions;
use Illuminate\Http\Exceptions\HttpResponseException;
use Illuminate\Http\Request;
use Illuminate\Validation\ValidationException;
use Symfony\Component\HttpKernel\Exception\AccessDeniedHttpException;
use Symfony\Component\HttpKernel\Exception\HttpExceptionInterface;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;

->withExceptions(function (Exceptions $exceptions) {
    $isApi = fn (Request $request) => $request->is('api/*');

    $exceptions->render(fn (ValidationException $e, Request $request) => $isApi($request)
        ? ApiResponse::error('The given data was invalid.', 422, $e->errors(), 'VALIDATION_ERROR')
        : null);

    $exceptions->render(fn (AuthenticationException $e, Request $request) => $isApi($request)
        ? ApiResponse::error('Unauthenticated.', 401, errorCode: 'UNAUTHENTICATED')
        : null);

    $exceptions->render(fn (AccessDeniedHttpException $e, Request $request) => $isApi($request)
        ? ApiResponse::error('This action is unauthorized.', 403, errorCode: 'FORBIDDEN')
        : null);

    $exceptions->render(fn (NotFoundHttpException $e, Request $request) => $isApi($request)
        ? ApiResponse::error('Resource not found.', 404, errorCode: 'NOT_FOUND')
        : null);

    // Remaining HTTP errors (405, 429 throttling, abort(...)) keep their status code.
    $exceptions->render(fn (HttpExceptionInterface $e, Request $request) => $isApi($request)
        ? ApiResponse::error($e->getMessage() ?: 'HTTP error.', $e->getStatusCode(), errorCode: 'HTTP_'.$e->getStatusCode())
        : null);

    $exceptions->render(function (Throwable $e, Request $request) use ($isApi) {
        // HttpResponseException already carries its own response, so let Laravel return it.
        if (! $isApi($request) || $e instanceof HttpResponseException) {
            return null;
        }

        return ApiResponse::error(
            config('app.debug') ? $e->getMessage() : 'Server error.',
            500,
            errorCode: 'SERVER_ERROR',
        );
    });
})
```

Rendering doesn't stop reporting. Exceptions are still logged as usual.
Change `api/*` if the API is served under a different prefix.

## 4. Domain-specific exceptions

Only add these when a real business rule needs one. A small base class
renders every domain exception through the same envelope, each with its
own machine-readable code:

```php
namespace App\Exceptions;

use App\Http\Responses\ApiResponse;
use Exception;
use Illuminate\Http\JsonResponse;

abstract class BusinessRuleException extends Exception
{
    protected int $status = 422;

    abstract public function errorCode(): string;

    public function render(): JsonResponse
    {
        return ApiResponse::error($this->getMessage(), $this->status, errorCode: $this->errorCode());
    }
}
```

```php
namespace App\Exceptions;

class InsufficientStockException extends BusinessRuleException
{
    public function errorCode(): string
    {
        return 'INSUFFICIENT_STOCK';
    }
}
```

Throw from an Action (or a shared Service), never from a controller:
`throw new InsufficientStockException("Not enough stock for SKU {$sku}.");`
