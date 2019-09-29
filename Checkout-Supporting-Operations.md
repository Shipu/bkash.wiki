`$checkout` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration).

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
