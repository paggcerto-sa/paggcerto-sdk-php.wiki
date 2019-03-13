O objetivo desse método é permitir a captura manual de um pagamento em duas etapas:

- O campo **isAuthorizedSale** do método [Pagamento com pré-captura](#pagamento-com-pré-captura) deve ser igual a **true**.
- Utilizar esse método para a captura efetiva do pagamento.

**Somente o titular possui acesso a esse método.**

```php
$result = $paggcerto->cardPayment()
    ->setPaymentId($payment->id)
    ->setAmount(158.35)
    ->paymentCapture();

print_r($result);
```