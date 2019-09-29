`$tokenized` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration#create-tokenized-api-instance).

In laravel use `Shipu\Bkash\Facades\Tokenized` instead of `$tokenized` if you want.

### Create Agreement
```php
$payerReference = 'your payerReference';
$callbackUrl = 'merchant callback url';

$tokenized->agreement()->create($payerReference, $callbackUrl);

or 

$tokenized->createAgreement($payerReference, $callbackUrl);

in laravel

Shipu\Bkash\Facades\Tokenized::agreement()->create($payerReference);

or 

Shipu\Bkash\Facades\Tokenized::createAgreement($payerReference);
```
`$callbackUrl` optional.

### Execute Agreement
```php
$tokenized->agreement()->execute($paymentId);

or 

$tokenized->executeAgreement($paymentId);
```
you can get `$paymentId` after [create agreement api](https://github.com/Shipu/bkash/wiki/Tokenized-Agreement#create-agreement) call.

### Agreement Status
```php
$tokenized->agreement()->status($agreementId);

or 

$tokenized->statusAgreement($agreementId);

```
you can get `$agreementId` after [execute agreement api](https://github.com/Shipu/bkash/wiki/Tokenized-Agreement#execute-agreement) call.

### Cancel Agreement
```php
$tokenized->agreement()->cancel($agreementId);

or 

$tokenized->cancelAgreement($agreementId);
```
you can get `$agreementId` after [execute agreement api](https://github.com/Shipu/bkash/wiki/Tokenized-Agreement#execute-agreement) call.



[← Tokenized](https://github.com/Shipu/bkash/wiki/Tokenized) | [Tokenized Checkout →](https://github.com/Shipu/bkash/wiki/Tokenized-Checkout)
