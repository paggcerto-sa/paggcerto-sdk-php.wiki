 É retornada uma lista com informações a respeito das instituições financeiras.

```php
try {
    $banks = $paggcerto->bank()->getRequest();

    print_r($banks);
} catch (Exception $e) {
    printf($e->toString());
}
```