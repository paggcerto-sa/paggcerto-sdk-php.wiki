O objetivo deste método é listar todos os usuários cadastrados.

Para ter acesso a esse método, é necessário ter a seguinte permissão: **account.users.readonly**

**Sem filtros**

```php
try {
$list = $paggcerto->user()
    ->usersList();

print_r($list);
} catch (Exception $e) {
    printf($e->toString());
}
```

**Com filtros**

```php
try {
$listWithFilters = $paggcerto->user()
    ->setFullName("João Mateus")
    ->setEmail("joao@email.com")
    ->setTaxDocument("123.123.123-87")
    ->setLength(2)
    ->setIndex(2)
    ->usersList();

print_r($listWithFilters);
} catch (Exception $e) {
    printf($e->toString());
}