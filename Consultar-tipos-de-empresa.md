Nesta consulta são retornados todos os tipos de empresa.

```php
try {
    $businessTypes = $paggcerto->businessType()->getRequest();

    print_r($businessTypes);
} catch (Exception $e) {
    printf($e->toString());
}
```