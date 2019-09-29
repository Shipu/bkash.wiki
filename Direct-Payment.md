`$payment` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration).

### Sale or Authorize
```php
$payment->direct()->saleOrAuthorize( $mandateId, $amount, $merchantInvoiceNumber, $payerReferenceNumber, $intent, $currency );

or 

$payment->saleOrAuthorize( $mandateId, $amount, $merchantInvoiceNumber, $payerReferenceNumber, $intent, $currency );
```
`$intent`, `$currency` optional.

### Capture
```php
$payment->direct()->capture($paymentId);

or 

$payment->captureDirect($paymentId);
```
you can get `$paymentId` after [sale or authorize](https://github.com/Shipu/bkash/wiki/Direct-Payment#sale-or-authorize) call.

### Query Payment
```php
$payment->direct()->query($paymentId);

or 

$payment->queryDirect($paymentId);
```
you can get `$paymentId` after [sale or authorize](https://github.com/Shipu/bkash/wiki/Direct-Payment#sale-or-authorize) call.

### Void Payment
```php
$payment->direct()->void($paymentId);

or 

$payment->voidDirect($paymentId);
```
you can get `$paymentId` after [sale or authorize](https://github.com/Shipu/bkash/wiki/Direct-Payment#sale-or-authorize) call.

