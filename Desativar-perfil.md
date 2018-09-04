O `roleId` deve ser informado para desativar o perfil. 

```php
try {
    $deactivate = $paggcerto->role()
        ->setRoleId("a0b1")
        ->deactivateRole();

    print_r($deactivate);
} catch (Exception $e) {
    printf($e->toString());
}
```