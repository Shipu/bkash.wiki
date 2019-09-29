`$tokenized` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration#create-tokenized-api-instance).

In laravel use `Shipu\Bkash\Facades\Tokenized` instead of `$tokenized` if you want.


### Search Transaction Details

`$tokenized` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration).

```php
$tokenized->support()->searchTransaction( $trxId );

or 

$tokenized->searchTransaction( $trxId );
```
you can get `$trxId` after [execute payment api](https://github.com/Shipu/bkash/wiki/Tokenized-Payment#execute-payment) call.


[← Tokenized Payment](https://github.com/Shipu/bkash/wiki/Tokenized-Payment) | [Tokenized Token →](https://github.com/Shipu/bkash/wiki/Tokenized-Token)
