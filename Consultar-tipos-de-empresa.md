Os métodos de consulta a seguir apresentam informações complementares para a criação da [[Conta titular]]. Para acessar estes métodos os usuário podem estar [[Sem autenticação]].

Nesta consulta são retornados todos os tipos de empresa.

```php
try {
    $businessTypes = $paggcerto->businessType()->getRequest();

    print_r($businessTypes);
} catch (Exception $e) {
    printf($e->toString());
}
```