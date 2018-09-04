O `roleId` deve ser informado para remover a permissão.

```php
try {
    $revokePermission = $paggcerto->roleConcept()
        ->setRoleId("a0b1")
        ->setScopes(["account.users.edit", "account.users.readonly"])
        ->roleRevokePermission();

    $this->assertTrue(true);
} catch (Exception $e) {
    printf($e->toString());
}
```