`$checkout` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration#create-checkout-api-instance).

In laravel use `Shipu\Bkash\Facades\Checkout` instead of `$checkout` if you want.

### Create Payment (Sale or Authorize)
```php
$payerReference = 'your payerReference';
$callbackUrl = 'merchant callback url';

$checkout->payment()->create( $amount, $merchantInvoiceNumber, $intent, $currency, $merchantAssociationInfo );

or 

$checkout->createPayment( $amount, $merchantInvoiceNumber, $intent, $currency, $merchantAssociationInfo );
```
`$intent`, `$currency` and `$merchantAssociationInfo` is optional. `$intent` default value `sale` and `$currency` default value `BDT`.

### Execute Payment
```php
$checkout->payment()->execute($paymentId);

or 

$checkout->executePayment($paymentId);
```
you can get `$paymentId` after [create payment](https://github.com/Shipu/bkash/wiki/Checkout-Payment#create-payment) call.

### Capture
```php
$checkout->payment()->capture($paymentId);

or 

$checkout->capturePayment($paymentId);
```
you can get `$paymentId` after [execute payment](https://github.com/Shipu/bkash/wiki/Checkout-Payment#execute-payment) call.

### Query Payment
```php
$checkout->payment()->queryPayment($paymentId);

or 

$checkout->queryPayment($paymentId);
```
you can get `$paymentId` after [execute payment](https://github.com/Shipu/bkash/wiki/Checkout-Payment#execute-payment) call.

### Void Payment
```php
$checkout->payment()->void($paymentId);

or 

$checkout->voidPayment($paymentId);
```
you can get `$paymentId` after [execute payment](https://github.com/Shipu/bkash/wiki/Checkout-Payment#execute-payment) call.

[← Checkout Api](https://github.com/Shipu/bkash/wiki/Checkout) | [Checkout Payout →](https://github.com/Shipu/bkash/wiki/Checkout-Payout)
