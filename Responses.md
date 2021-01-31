The following are all methods you can use to set up your HTTP response.

### statusCode

It sets the status code.

```php
$builder
    ->when()
        ...
    ->then()
        ->statusCode(500);
```

### headers

It sets the headers.

```php
$builder
    ->when()
        ...
    ->then()
        ->headers([
            'Content-Type' => 'application/json'
        ]);
```

### body

It sets the body.

```php
$builder
    ->when()
        ...
    ->then()
        ->body('hello world');
```

### json

It sets the json response.

```php
$builder
    ->when()
        ...
    ->then()
        ->json(['foo' => 'bar']);
```