O objetivo deste método é enviar o comprovante da transação para o cliente.

Para ter acesso a esse método, é necessário ter a seguinte permissão: **payments.create**.

```php
$receipt = $paggcerto->cardPayment()
    ->setNsu("1005")
    ->setEmail("alves@email.com")
    ->sendReceipt();
```