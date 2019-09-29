**bkash will provide all information when a merchant on-boarding.**

### Grant Token

```php
use Shipu\Bkash\Apis\Payment\PaymentBaseApi;

$tokenApi = new PaymentBaseApi($paymentConfig);
$grandToken = $tokenApi->grantToken();

$grandToken()->id_token; // return only id_token
$grandToken()->refresh_token; // return only refresh_token
$grandToken()->statusCode; // return only statusCode
$grandToken()->statusMessage; // return only statusMessage

or 

$payment->getToken(); // return only id_token
```
`$payment` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration#create-direct-payment-api-instance).

In laravel use `Shipu\Bkash\Facades\Payment` instead of `$payment` if you want.

### Refresh Token

```php
use Shipu\Bkash\Apis\Payment\PaymentBaseApi;

$tokenApi = new PaymentBaseApi($paymentConfig);
$refreshToken = $tokenApi->refreshToken( $refreshToken );

$refreshToken()->id_token; // return only id_token
$refreshToken()->refresh_token; // return only refresh_token
$refreshToken()->statusMessage; // return only statusMessage
```
you can get `$refreshToken` after tokenized grant token call.


[← Tokenized Supporting Operations](https://github.com/Shipu/bkash/wiki/Tokenized-Supporting-Operations)
