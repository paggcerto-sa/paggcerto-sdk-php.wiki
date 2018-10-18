A seguir serão apresentados todos os métodos com funcionalidades para o gerenciamento dos usuários. Os usuários são pessoas que realizam operações em uma conta com a permissão do titular, é necessário que o usuário esteja associado a um perfil. Os usuários recém-criados receberão por e-mail o _hash_ de autenticação, que será utilizado no método [[Autenticar com Hash]].

Para acessar esse método é necessário ter a seguinte permissão: **account.users.edit**

```php    
try {
$createdUser = $paggcerto->user()
    ->setRoleId("a0b1")
    ->setFullName("João Mateus dos Santos")
    ->setEmail("joao@email.com")
    ->setTaxDocument("123.123.123-87")
    ->setAppUrl("http://meuaplicativo.com.br")
    ->createUser();

print_r($createdUser);
} catch (Exception $e) {
    printf($e->toString());
}