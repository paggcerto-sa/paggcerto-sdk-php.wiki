Informar o `roleId` para ativar o perfil. 

```php
$activate = $paggcerto->role()
    ->setRoleId("a0b1")
    ->activateRole();

print_r($activate);
```