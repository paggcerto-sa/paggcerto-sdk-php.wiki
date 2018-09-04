Para que o usuário acesse as funcionalidades é necessário que ele esteja vinculado à um perfil e que este perfil tenha as devidas permissões. Para conceder as permissões é necessário informar o `roleId`.

```php
try {
    $grantPermission = $paggcerto->roleConcept()
        ->setRoleId("a0b1")
        ->setScopes(["account.users.edit", "account.users.readonly"])
        ->roleGrantPermission();
        
    $this->assertTrue(true);
} catch (Exception $e) {
    printf($e->toString());
}
```