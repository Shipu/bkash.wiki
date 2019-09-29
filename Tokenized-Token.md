**bkash will provide all information when a merchant on-boarding.**

### Grant Token

```php
use Shipu\Bkash\Apis\Tokenized\TokenizedBaseApi;

$tokenApi = new TokenizedBaseApi($tokenizedConfig);
$grandToken = $tokenApi->grantToken();

$grandToken()->id_token; // return only id_token
$grandToken()->refresh_token; // return only refresh_token
$grandToken()->statusCode; // return only statusCode
$grandToken()->statusMessage; // return only statusMessage

or 

$tokenized->getToken(); // return only id_token
```
`$tokenized` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration#create-tokenized-api-instance).

In laravel use `Shipu\Bkash\Facades\Tokenized` instead of `$tokenized` if you want.

### Refresh Token

```php
use Shipu\Bkash\Apis\Tokenized\TokenizedBaseApi;

$tokenApi = new TokenizedBaseApi($tokenizedConfig);
$refreshToken = $tokenApi->refreshToken( $refreshToken );

$refreshToken()->id_token; // return only id_token
$refreshToken()->refresh_token; // return only refresh_token
$refreshToken()->statusMessage; // return only statusMessage
```
you can get `$refreshToken` after tokenized grant token call.


[← Tokenized Supporting Operations](https://github.com/Shipu/bkash/wiki/Tokenized-Supporting-Operations)
