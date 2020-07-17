`$checkout` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration#create-checkout-api-instance).

In laravel use `Shipu\Bkash\Facades\Checkout` instead of `$checkout` if you want.

### Query Organization Balance
```php
$checkout->support()->queryOrganizationBalance();

or 

$checkout->queryOrganizationBalance();
```

### Intra-Account Transfer
```php
$checkout->support()->intraAccountTransfer( $amount, $transferType, $currency );

or 

$checkout->intraAccountTransfer( $amount, $transferType, $currency);
```
`$currency` is optional. `$currency` default value `BDT`.

### Search Transaction Details

```php
$checkout->support()->searchTransaction( $trxId );

or 

$checkout->searchTransaction( $trxId );
```
you can get `$trxId` after [checkout execute payment api](https://github.com/Shipu/bkash/wiki/Checkout-Payment#execute-payment) call.

### Refund

```php
$checkout->support()->refundTransaction( $amount, $paymentID, $trxID, $reason, $sku );

or 

$checkout->refundTransaction( $amount, $paymentID, $trxID, $reason, $sku );
```
you can get `$paymentID` and `$trxId` after [checkout execute payment api](https://github.com/Shipu/bkash/wiki/Checkout-Payment#execute-payment) call.

### Refund Status

```php
$checkout->support()->refundStatus( $paymentID, $trxID );

or 

$checkout->refundStatus( $paymentID, $trxID );
```
you can get `$paymentID` and `$trxId` after [checkout execute payment api](https://github.com/Shipu/bkash/wiki/Checkout-Payment#execute-payment) call.


[← Checkout Payout](https://github.com/Shipu/bkash/wiki/Checkout-Payout) | [Checkout Token →](https://github.com/Shipu/bkash/wiki/Checkout-Token)
