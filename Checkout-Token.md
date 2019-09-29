**bkash will provide all information when a merchant on-boarding.**

### Grant Token

```php
use Shipu\Bkash\Apis\Checkout\CheckoutBaseApi;

$tokenApi = new CheckoutBaseApi($checkoutConfig);
$grandToken = $tokenApi->grantToken();

$grandToken()->id_token; // return only id_token
$grandToken()->refresh_token; // return only refresh_token
$grandToken()->statusCode; // return only statusCode
$grandToken()->statusMessage; // return only statusMessage

or

$checkout->getToken(); // return only id_token
```
`$checkout` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration#create-checkout-api-instance).

In laravel use `Shipu\Bkash\Facades\Checkout` instead of `$checkout` if you want.

### Refresh Token

```php
use Shipu\Bkash\Apis\Checkout\CheckoutBaseApi;

$tokenApi = new CheckoutBaseApi($checkoutConfig);
$refreshToken = $tokenApi->refreshToken( $refreshToken );

$refreshToken()->id_token; // return only id_token
$refreshToken()->refresh_token; // return only refresh_token
$refreshToken()->statusMessage; // return only statusMessage
```
you can get `$refreshToken` after tokenized grant token call.

[← Checkout Supporting Operations](https://github.com/Shipu/bkash/wiki/Checkout-Supporting-Operations)
