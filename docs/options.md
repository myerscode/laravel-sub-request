# Headers, cookies and middleware

## Headers

Pass a `$headers` array after `$input`:

```php
$dispatcher->get('/api/users', [], [
    'Authorization' => 'Bearer my-token',
    'Accept' => 'application/json',
]);

SubRequest::dispatch('GET', '/api/users', [], ['Authorization' => 'Bearer my-token']);
subrequest('GET', '/api/users', [], ['Authorization' => 'Bearer my-token']);
```

The headers are set on the sub request and on the current request while it runs. Original values are restored afterwards; a header that did not exist is removed.

## Cookies

Pass a `$cookies` array after `$headers`:

```php
$dispatcher->get('/api/profile', [], [], ['session_id' => 'abc123']);

$dispatcher->post('/api/data', ['key' => 'value'], ['Accept' => 'application/json'], ['session_id' => 'abc123']);
```

Cookies are restored the same way as headers.

## Skipping middleware

`withoutMiddleware()` excludes middleware from the next dispatch only:

```php
use App\Http\Middleware\Authenticate;
use App\Http\Middleware\RateLimiter;

$dispatcher->withoutMiddleware(Authenticate::class)->get('/api/internal');

$dispatcher
    ->withoutMiddleware(Authenticate::class)
    ->withoutMiddleware(RateLimiter::class)
    ->post('/api/internal', $data);

$dispatcher->withoutMiddleware([Authenticate::class, RateLimiter::class])->get('/api/internal');
```

The exclusion list is cleared after each dispatch, and the route's own excluded middleware is restored.
