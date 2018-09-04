Informar o `roleId` para ativar o perfil. 

```php
try {
    $activate = $paggcerto->role()
        ->setRoleId("a0b1")
        ->activateRole();

    print_r($activate);
} catch (Exception $e) {
    printf($e->toString());
}
```