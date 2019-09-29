`$payment` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration).

### Create Payment (Sale or Authorize)
```php
$payment->checkout()->create( $amount, $merchantInvoiceNumber, $intent, $currency );

or 

$payment->createCheckout( $amount, $merchantInvoiceNumber, $intent, $currency );
```
`$intent`, `$currency` optional.

### Execute Payment
```php
$payment->checkout()->execute($paymentId);

or 

$payment->executeCheckout($paymentId);
```
you can get `$paymentId` after [create payment](https://github.com/Shipu/bkash/wiki/Payment-Checkout#create-payment) call.

### Capture
```php
$payment->checkout()->capture($paymentId);

or 

$payment->captureCheckout($paymentId);
```
you can get `$paymentId` after [execute payment](https://github.com/Shipu/bkash/wiki/Payment-Checkout#execute-payment) call.

### Query Payment
```php
$payment->checkout()->queryPayment($paymentId);

or 

$payment->queryCheckout($paymentId);
```
you can get `$paymentId` after [execute payment](https://github.com/Shipu/bkash/wiki/Payment-Checkout#execute-payment) call.

### Void Payment
```php
$payment->checkout()->void($paymentId);

or 

$payment->voidCheckout($paymentId);
```
you can get `$paymentId` after [execute payment](https://github.com/Shipu/bkash/wiki/Payment-Checkout#execute-payment) call.

