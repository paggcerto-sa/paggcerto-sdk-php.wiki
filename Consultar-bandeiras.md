O método de consultar bandeiras retorna uma lista com todas as bandeiras aceitas pela Paggcerto e suas respectivas regras de processamento (expressões regulares).

```php
$result = $paggcerto->cardPayment()
   ->getCardsBrands();

print_r($result->bins());
```