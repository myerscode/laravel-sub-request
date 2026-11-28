# Dispatching requests

A sub request goes through the router in the same PHP process, so it skips the network round trip. It returns a Symfony `Response`.

## Three ways to dispatch

```php
use Myerscode\Laravel\SubRequest\Dispatcher;
use Myerscode\Laravel\SubRequest\SubRequest;

class MyController
{
    public function __construct(private readonly Dispatcher $subRequest) {}

    public function withInjection()
    {
        return $this->subRequest->post('/auth', ['foo' => 'bar']);
    }

    public function withFacade()
    {
        return SubRequest::dispatch('GET', '/details', ['foo' => 'bar']);
    }

    public function withHelper()
    {
        return subrequest('GET', '/details', ['foo' => 'bar']);
    }
}
```

## Verb shortcuts

`Dispatcher` has a method per verb. Each takes `$url`, then optional `$input`, `$headers` and `$cookies` arrays.

```php
$dispatcher->get('/url', $data);
$dispatcher->post('/url', $data);
$dispatcher->put('/url', $data);
$dispatcher->patch('/url', $data);
$dispatcher->delete('/url', $data);
$dispatcher->options('/url', $data);
```

`dispatch(string $method, string $url, array $input = [], array $headers = [], array $cookies = [])` accepts any verb, case-insensitive.

## The helper

`subrequest($method, $route, $input = [], $headers = [], $cookies = [])` accepts `$input` as an array or a `Collection`. `$method` must be one of `GET`, `POST`, `PUT`, `DELETE`, `OPTIONS`, `PATCH` in upper case; anything else throws `InvalidArgumentException`.

## State is restored

During a dispatch the current request's method, input, headers and cookies are swapped for the sub request's values. After the sub request returns they are put back, so the outer request is unchanged.
