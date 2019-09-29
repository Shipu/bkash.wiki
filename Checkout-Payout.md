`$checkout` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration).

### B2C Payment
```php
$checkout->payment()->b2cPayment( $amount, $merchantInvoiceNumber, $receiverMSISDN, $currency );

or 

$checkout->b2cPayment( $amount, $merchantInvoiceNumber, $receiverMSISDN, $currency );
```
`$currency` is optional. `$currency` default value `BDT`.
