Informar o `ID` para ativar o usuário. 

Para ter acesso a esse método, é necessário ter a seguinte permissão: **account.users.edit**

```php
try {
$activate = $paggcerto->user()
    ->setId("d2e2")
    ->activateUser();

print_r($activate);
} catch (Exception $e) {
    printf($e->toString());
}