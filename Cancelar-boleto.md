O cancelamento do boleto somente será efetuado se seu pagamento estiver **pendente**.

Para ter acesso a esse método, é necessário ter a seguinte permissão: **payments.create**.

```php
 $result = $paggcerto->bankSlipPayment()
    ->setNumber("10000002345")
    ->cancel();
    
print_r($result);
```