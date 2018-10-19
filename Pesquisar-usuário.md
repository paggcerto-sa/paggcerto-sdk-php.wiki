Esse método deve ser utilizado quando se deseja pesquisar um usuário específico, para isso o `ID` do usuário deve ser informado. 

Para ter acesso a esse método, é necessário ter a seguinte permissão: **account.users.readonly**

```php
try {
$search = $paggcerto->user()
    ->setId("d2e2")
    ->searchUser();

print_r($search);
} catch (Exception $e) {
    printf($e->toString());
}