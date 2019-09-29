`$tokenized` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration#create-tokenized-api-instance).

In laravel use `Shipu\Bkash\Facades\Tokenized` instead of `$tokenized` if you want.

### Checkout Create (/tokenized/checkout/create)
```php
$tokenized->checkout()->create( $mode, $callbackUrl, $payerReference, $agreementId, $amount, $merchantInvoiceNumber, $currency, $intent)

or 

$tokenized->create( $mode, $callbackUrl, $payerReference, $agreementId, $amount, $merchantInvoiceNumber, $currency, $intent );
```
Only `$mode` required.

### Checkout Execute (/tokenized/checkout/execute)
```php
$tokenized->checkout()->execute( $paymentId )

or 

$tokenized->execute( $paymentId )
```
you can get `$paymentId` after [checkout create api](https://github.com/Shipu/bkash/wiki/Tokenized-Checkout#checkout-create-tokenizedcheckoutcreate) call.



[← Tokenized Agreement](https://github.com/Shipu/bkash/wiki/Tokenized-Agreement) | [Tokenized Payment →](https://github.com/Shipu/bkash/wiki/Tokenized-Payment)
