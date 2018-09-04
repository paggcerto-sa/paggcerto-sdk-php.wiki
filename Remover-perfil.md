Para remover um perfil deve ser informado o `roleId`.

```php
try {
    $delete = $paggcerto->role()
        ->setRoleId("a0b1")
        ->deleteRole();

    print_r($delete);
} catch (Exception $e) {
    printf($e->toString());
}
``` 