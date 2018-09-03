Com a utilização desta consulta são retornadas as informações de todos os ramos de atividades.

```php
try {
    $businessActivities = $paggcerto->businessActivity()->getRequest();

    print_r($businessActivities);
} catch (Exception $e) {
    printf($e->toString());
}
```