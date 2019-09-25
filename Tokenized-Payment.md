`$tokenized` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration).

#### Create Payment
```php
$tokenized->payment()->create( $agreementId, $amount, $merchantInvoiceNumber, $callbackUrl, $intent, $currency);

or 

$tokenized->createPayment($agreementId, $amount, $merchantInvoiceNumber, $callbackUrl, $intent, $currency);
```
you can get `$agreementId` after execute agreement api call. `$callbackUrl`, `$intent` and `$currency` optional.

#### Execute Agreement
```php
$tokenized->payment()->execute($paymentId);

or 

$tokenized->executePayment($paymentId);
```
you can get `$paymentId` after create payment api call

#### Payment Status
```php
$tokenized->payment()->status($paymentId);

or 

$tokenized->statusPayment($paymentId);
```
you can get `$paymentId` after create payment api call


[← Tokenized Checkout](https://github.com/Shipu/bkash/wiki/Tokenized-Checkout) | [Tokenized Supporting Operations →](https://github.com/Shipu/bkash/wiki/Tokenized-Supporting-Operations)
