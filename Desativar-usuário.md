O `ID` deve ser informado para desativar o usuário. 

Para ter acesso a esse método, é necessário ter a seguinte permissão: **account.users.edit**

```php
try {
 $deactivate = $paggcerto->user()
    ->setId("d2e2")
    ->deactivateUser();

print_r($deactivate);
} catch (Exception $e) {
    printf($e->toString());
}