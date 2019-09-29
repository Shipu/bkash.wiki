`$checkout` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration#create-checkout-api-instance).

In laravel use `Shipu\Bkash\Facades\Checkout` instead of `$checkout` if you want.

### B2C Payment
```php
$checkout->payment()->b2cPayment( $amount, $merchantInvoiceNumber, $receiverMSISDN, $currency );

or 

$checkout->b2cPayment( $amount, $merchantInvoiceNumber, $receiverMSISDN, $currency );
```
`$currency` is optional. `$currency` default value `BDT`.

[← Checkout Payment](https://github.com/Shipu/bkash/wiki/Checkout-Payment) | [Checkout Supporting Operations →](https://github.com/Shipu/bkash/wiki/Checkout-Supporting-Operations)
