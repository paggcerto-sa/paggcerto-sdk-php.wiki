#### Sem filtros

```php
$list = $paggcerto->role()
    ->rolesList();

print_r($list);
```

#### Com filtros

```php
$listWithFilters = $paggcerto->role()
    ->setLength(2)
    ->setIndex(2)
    ->rolesList();

print_r($listWithFilters);
```