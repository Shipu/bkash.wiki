`$tokenized` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration#create-tokenized-api-instance).

In laravel use `Shipu\Bkash\Facades\Tokenized` instead of `$tokenized` if you want.

### Create Payment
```php
$tokenized->payment()->create( $agreementId, $amount, $merchantInvoiceNumber, $callbackUrl, $intent, $currency);

or 

$tokenized->createPayment($agreementId, $amount, $merchantInvoiceNumber, $callbackUrl, $intent, $currency);
```
you can get `$agreementId` after [execute agreement api](https://github.com/Shipu/bkash/wiki/Tokenized-Agreement#execute-agreement) call. `$callbackUrl`, `$intent` and `$currency` optional.

### Execute Payment
```php
$tokenized->payment()->execute($paymentId);

or 

$tokenized->executePayment($paymentId);
```
you can get `$paymentId` after [create payment api](https://github.com/Shipu/bkash/wiki/Tokenized-Payment#create-payment) call

### Payment Status
```php
$tokenized->payment()->status($paymentId);

or 

$tokenized->statusPayment($paymentId);
```
you can get `$paymentId` after [execute payment api](https://github.com/Shipu/bkash/wiki/Tokenized-Payment#execute-payment) call



[← Tokenized Checkout](https://github.com/Shipu/bkash/wiki/Tokenized-Checkout) | [Tokenized Supporting Operations →](https://github.com/Shipu/bkash/wiki/Tokenized-Supporting-Operations)
