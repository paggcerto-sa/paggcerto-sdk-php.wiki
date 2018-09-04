O titular da conta pode configurar perfis de usuários para que outras pessoas possam realizar operações na conta do titular. O perfil determina quais funcionalidades (métodos ou recursos) os usuários podem ter acesso. 

```php
try {
    $createdRole = $paggcerto->role()
        ->setName("Administrador")
        ->createRole();

    print_r($createdRole);
} catch (Exception $e) {
    printf($e->toString());
}
```