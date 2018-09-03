Neste método são exibidas todas as informações do titular da conta.

```php
try {
    $presets = $paggcerto->account()->getSetupHolderAccount();

    print_r($presets);
} catch (Exception $e) {
    printf($e->toString());
}
```