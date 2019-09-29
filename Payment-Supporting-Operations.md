`$payment` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration#create-direct-payment-api-instance).

In laravel use `Shipu\Bkash\Facades\Payment` instead of `$payment` if you want.

### Query Organization Balance
```php
$payment->support()->queryOrganizationBalance();

or 

$payment->queryOrganizationBalance();
```

### Intra-Account Transfer
```php
$payment->support()->intraAccountTransfer( $amount, $transferType, $currency );

or 

$payment->intraAccountTransfer( $amount, $transferType, $currency);
```
`$currency` is optional. `$currency` default value `BDT`.

### Search Transaction Details

```php
$payment->support()->searchTransaction( $trxId );

or 

$payment->searchTransaction( $trxId );
```
you can get `$trxId` after [checkout execute payment api](https://github.com/Shipu/bkash/wiki/Payment-Checkout#execute-payment) call.

### Refund

```php
$payment->support()->refund( $trxId, $amount, $currency );

or 

$payment->refund( $trxId, $amount, $currency );
```
you can get `$trxId` after [checkout execute payment api](https://github.com/Shipu/bkash/wiki/Payment-Checkout#execute-payment) call. `$currency` is optional. `$currency` default value `BDT`.

