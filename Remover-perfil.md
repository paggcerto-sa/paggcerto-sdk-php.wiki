Para remover um perfil deve ser informado o `roleId`.

```php
$delete = $paggcerto->role()
    ->setRoleId("a0b1")
    ->deleteRole();

print_r($delete);
``` 