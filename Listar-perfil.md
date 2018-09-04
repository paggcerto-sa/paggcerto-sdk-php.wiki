#### Sem filtros

```php
try {
    $list = $paggcerto->role()
        ->rolesList();

    print_r($list);
} catch (Exception $e) {
    printf($e->toString());
}
```

#### Com filtros

```php
try {
    $listWithFilters = $paggcerto->role()
        ->setLength(2)
        ->setIndex(2)
        ->rolesList();

    print_r($listWithFilters);
} catch (Exception $e) {
    printf($e->toString());
}
```