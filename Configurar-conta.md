Com a configuração da conta podem ser alteradas as seguintes informações:
- Conta bancária;
- A descrição que irá constar na fatura do cliente                    ;
- Endereço;
- Escoher o dia para repasse: 2 ou 32 dias;

```php
try {
    $presetsHolder = $paggcerto->account()
        ->setUserPassword("12345678")
        ->setPhone("(79) 2946-7954")
        ->setMobile("(79) 99999-9999")
        ->setComercialName("Esporte e CIA")
        ->setSoftDescriptor("Esportes ME")
        ->setTransferPlanDays(32)
        ->setTransferPlanAnticipated(true)
        ->setBankAccountBankNumber("001")
        ->setBankAccountNumber("31232156132-12")
        ->setBankAccountBranchNumber("0031")
        ->setBankAccountVariation("001")
        ->setBankAccountType("corrente")
        ->setBankAccountIsJuridic(true)
        ->setAddressCityCode("2800308")
        ->setAddressDistrict("Farolândia")
        ->setAddressLine1("Rua Silvio do Espírito Santos Seixas")
        ->setAddressLine2("Ap 001, Cleveland House")
        ->setAddressStreetNumber("92")
        ->setAddressZipCode("49030-423")
        ->setupHolderAccount();
        
    $this->assertTrue(true);
} catch (Exception $e) {
    printf($e->toString());
}
```