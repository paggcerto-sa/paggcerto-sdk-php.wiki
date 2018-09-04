Este método é utilizado quando se deseja buscar um perfil específico, para isso o `roleId` do perfil deve ser informado. 

```php
$search = $paggcerto->role()
    ->setRoleId("a0b1")
    ->searchRole();

print_r($search);
```