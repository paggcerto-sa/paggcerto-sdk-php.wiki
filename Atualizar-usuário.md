Com a utilização deste método os dados do usuário serão atualizados, para isso é necessário informar o `id` do usuário desejado. 

Para ter acesso a esse método, é necessário ter a seguinte permissão: **account.users.edit**.

```php
try {
$updatedUser = $paggcerto->user()
    ->setId("d2e2")
    ->setRoleId("a0b1")
    ->setFullName("João Mateus dos Santos")
    ->setEmail("joao@email.com")
    ->setTaxDocument("123.123.123-87")
    ->updateUser();

print_r($updatedUser);
} catch (Exception $e) {
    printf($e->toString());
}