Ao utilizar esta consulta são retornadas as informações a respeito das medias de marketing, que possibilitaram o usuário conhecer a Paggcerto.

```php
try {
    $marketingMedias = $paggcerto->marketingMedia()->getRequest();

    print_r($marketingMedias);
} catch (Exception $e) {
    printf($e->toString());
}
```