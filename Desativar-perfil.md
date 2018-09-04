O `roleId` deve ser informado para desativar o perfil. 

```php
 $deactivate = $paggcerto->role()
    ->setRoleId("a0b1")
    ->deactivateRole();

print_r($deactivate);
```