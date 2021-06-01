Expectations are constraints that request must meet to return the right response.

### pathIs

It expects for a path.

```php
$builder
    ->when()
        ->pathIs('/v1/products')
    ->then()
        ...
```

### pathMatch

It expects for a path pattern.

```php
$builder
    ->when()
        ->pathMatch('/v1\/products\/[0-9]+/')
    ->then()
        ...
```

### methodIs

It expects for a method.

```php
$builder
    ->when()
        ->methodIs('POST')
    ->then()
        ...
```

### queryParamIs

It expects for a query parameter with specific value (for example term=bluebird).

```php
$builder
    ->when()
        ->queryParamIs('page', '5')
    ->then()
        ...
```

### queryParamExists

It expects a query parameter exists.

```php
$builder
    ->when()
        ->queryParamExists('pages')
    ->then()
        ...
```

### queryParamNotExist

It expects a query parameter does not exists.

```php
$builder
    ->when()
        ->queryParamNotExist('pages')
    ->then()
        ...
```

### queryParamsAre

It expects for a query parameters set with specific values.

```php
$builder
    ->when()
        ->queryParamsAre([
            'pages' => '30',
            'npage' => '5'
        ])
    ->then()
        ...
```

### queryParamsExist

It expects a query parameters set exists.

```php
$builder
    ->when()
        ->queryParamsExist([
            'pages',
            'npage'
        ])
    ->then()
        ...
```

### queryParamsNotExist

It expects a query parameters set does not exists.

```php
$builder
    ->when()
        ->queryParamsNotExist([
            'pages',
            'npage'
        ])
    ->then()
        ...
```

### headerIs

It expects for a header with specific value (for example Content-Type: text/html).

```php
$builder
    ->when()
        ->headerIs('Content-Type', 'text/html')
    ->then()
        ...
```

### headerIsNot

It expects for a header with non-specific value (for example different of Content-Type: text/html).

```php
$builder
    ->when()
        ->headerIsNot('Authorization', 'Basic dXNlcjpwYXNz')
    ->then()
        ...
```

### headerExists

It expects a header exists.

```php
$builder
    ->when()
        ->headerExists('Authorization')
    ->then()
        ...
```

### headerNotExist

It expects a header does not exist.

```php
$builder
    ->when()
        ->headerNotExist('Authorization')
    ->then()
        ...
```

### headersAre

It expects for a headers set with specific values.

```php
$builder
    ->when()
        ->headersAre([
            'Authorization' => 'Bearer YourToken',
            'Content-Type' => 'application/json'
        ])
    ->then()
        ...
```

### headersExist

It expects a headers set exists.

```php
$builder
    ->when()
        ->headersExist([
            'Authorization',
            'Content-Type'
        ])
    ->then()
        ...
```

### headersNotExist

It expects a headers set does not exists.

```php
$builder
    ->when()
        ->headersNotExist([
            'Authorization',
            'Content-Type'
        ])
    ->then()
        ...
```
