Pagamento com cartão pode ser realizado a vista ou parcelado, utilizando múltiplos cartões e com possibilidade de split de pagamento. Cada transação de cartão deve obedecer requisitos pré-determinados: validade, limite financeiro do cartão, nome do titular do cartão e código de segurança. Nesta seção são exibidos os métodos para sua utilização.

A tabela abaixo apresenta alguns cartões para a realização de testes em nosso ambiente sandbox. Neste ambiente o nome do titular, a data de validade e o cvv podem ser fictícios:

 Bandeira| Nº do cartão
 :--------|:---------
 AMEX | 349881342411264 
 DINERSCLUB | 30386724055675
 ELO | 6363693078504487 
 HIPERCARD | 6062820640453968
 MASTERCARD | 5111925270937702
 VISA | 4929915748910899
 

O método de consultar bandeiras retorna uma lista com todas as bandeiras aceitas pela Paggcerto e suas respectivas regras de processamento (expressões regulares).

```php
$result = $paggcerto->cardPayment()
   ->getCardsBrands();

print_r($result->bins());
```