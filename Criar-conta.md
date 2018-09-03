Este método é utilizado para o cadastro da conta do titular. Após a finalização deste cadastro, deve ser realizada a autenticação do titular da conta.
```php
try {
    $holder = $paggcerto->account()
        ->setHolderFullName("Mariana Fulano de Tal")
        ->setHolderBirthDate("1995-01-18")
        ->setHolderGender("F")
        ->setHolderTaxDocument("927.228.895-95")
        ->setHolderPhone("(79) 2946-7954")
        ->setHolderMobile("(79) 99999-9999")
        ->setCompanyTradeName("Esportes ME")
        ->setCompanyFullName("Mariana e Emanuelly Esportes ME")
        ->setCompanyTaxDocument("94.467.995/0001-49")
        ->setBusinessTypeId("vL")
        ->setAddressCityCode("2800308")
        ->setAddressDistrict("Farolândia")
        ->setAddressLine1("Rua Silvio do Espírito Santos Seixas")
        ->setAddressLine2("Ap 001, Cleveland House")
        ->setAddressStreetNumber("92")
        ->setAddressZipCode("49030-423")
        ->setBankAccountBankNumber("001")
        ->setBankAccountNumber("31232156132-12")
        ->setBankAccountBranchNumber("0031")
        ->setBankAccountVariation("001")
        ->setBankAccountType("corrente")
        ->setBankAccountIsJuridic(true)
        ->setUserEmail("mariana@email.com")
        ->setUserPassword("12345678")
        ->setBusinessActivityId("MA")
        ->setMarketingMediaId("k5")
        ->setTransferPlanDays(32)
        ->setTransferPlanAnticipated(true)
        ->createHolderAccount();
    
    print_r($holder);
} catch (Exception $e) {
    printf($e->toString());
} 
```