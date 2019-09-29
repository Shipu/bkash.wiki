`$payment` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration#create-direct-payment-api-instance).

In laravel use `Shipu\Bkash\Facades\Payment` instead of `$payment` if you want.

### B2C Payment
```php
$payment->payout()->b2cPayment( $amount, $merchantInvoiceNumber, $receiverMSISDN, $currency );

or 

$payment->b2cPayment( $amount, $merchantInvoiceNumber, $receiverMSISDN, $currency );
```
`$currency` is optional. `$currency` default value `BDT`.
