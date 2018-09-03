Com a utilização desta consulta são retornadas as informações a respeito das cidades que estão localizadas no estado informado no *endpoint*.

```php
try {
    $cities = $paggcerto->city()->getRequest(["SE"]);

    print_r($cities);
} catch (Exception $e) {
    printf($e->toString());
}
```