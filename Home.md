The **Mock Builder** creates a fluid interface to build HTTP mocks with an expressive syntax to test with Guzzle, Symfony or others HTTP Clients. The main idea of Mock Builder is to create an expectation and to return a predefined response. Take a look at the following example:

```php
use EasyHttp\MockBuilder\HttpMock;
use EasyHttp\MockBuilder\MockBuilder;
use GuzzleHttp\HandlerStack;
use GuzzleHttp\Client;

$builder = new MockBuilder();
$builder
    ->when()
        ->pathIs('/v1/products')
        ->methodIs('POST')
    ->then()
        ->body('bar');

$mock = new HttpMock($builder);

$client = new Client(['handler' => HandlerStack::create($mock)]);
$client
    ->post('/v1/products')
    ->getBody()
    ->getContents(); // bar
```

The `when()` method creates an expectation to store all constraints to meet the request. In the above example the request must meet `POST` method and `/v1/products` path. When this constrains are meet the mock returns the response created with `then()` method. In this case the response must return the string `bar` in the body content and by default the statusCode 200.