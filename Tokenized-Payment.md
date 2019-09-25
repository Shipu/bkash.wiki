
#### Create Payment
```php
$agreement = $tokenized->payment()->create( $agreementId, $amount, $merchantInvoiceNumber, $callbackUrl, $intent, $currency);

or 

$agreement = $tokenized->createPayment($agreementId, $amount, $merchantInvoiceNumber, $callbackUrl, $intent, $currency);
```
you can get `agreementId` after execute agreement api call. `$callbackUrl`, `$intent` and `$currency` optional.


