Para atualizar o perfil é necessário informado o identificador  único `roleId` do perfil desejado.

```php
$updatedRole = $paggcerto->role()
    ->setName("Admin Update Test")
    ->setActive(true)
    ->setRoleId("a0b1")
    ->updateRole();

print_r($updatedRole);
```