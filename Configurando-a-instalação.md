**Sem auth**

```php
require 'vendor/autoload.php';

use Paggcerto\Auth;
use Paggcerto\Auth\NoAuth;

$endpoint = "prod";

$paggcerto = new Paggcerto(new NAuth, $endpoint);
```
**Por auth com credenciais**

```php
require 'vendor/autoload.php';

use Paggcerto\Auth;
use Paggcerto\Auth\Auth;

$endpoint = "prod";
$user = "example@email.com";
$password = "12345678";

$paggcerto = new Paggcerto(new Auth($user, $password), $endpoint);
```
**Por auth com hash**

```php
require 'vendor/autoload.php';

use Paggcerto\Auth;
use Paggcerto\Auth\Auth;

$endpoint = "prod";
$hash = "Ehjikkja585569779efwrf.ihuheyvvc872622791ndbdehv";

$paggcerto = new Paggcerto(new AuthHash($hash), $endpoint);
```