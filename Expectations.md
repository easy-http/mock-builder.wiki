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

### queryParamNotExists

It expects a query parameter does not exists.

```php
$builder
    ->when()
        ->queryParamNotExists('pages')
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

### queryParamsExists

It expects a query parameters set exists.

```php
$builder
    ->when()
        ->queryParamsExists([
            'pages',
            'npage'
        ])
    ->then()
        ...
```

### queryParamsNotExists

It expects a query parameters set does not exists.

```php
$builder
    ->when()
        ->queryParamsNotExists([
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

### headerExists

It expects a header exists.

```php
$builder
    ->when()
        ->headerExists('Authorization')
    ->then()
        ...
```

### headerNotExists

It expects a header does not exist.

```php
$builder
    ->when()
        ->headerNotExists('Authorization')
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

### headersExists

It expects a headers set exists.

```php
$builder
    ->when()
        ->headersExists([
            'Authorization',
            'Content-Type'
        ])
    ->then()
        ...
```

### headersNotExists

It expects a headers set does not exists.

```php
$builder
    ->when()
        ->headersNotExists([
            'Authorization',
            'Content-Type'
        ])
    ->then()
        ...
```
