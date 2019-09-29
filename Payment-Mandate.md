`$payment` initialization [here](https://github.com/Shipu/bkash/wiki/Configuration#create-direct-payment-api-instance).

In laravel use `Shipu\Bkash\Facades\Payment` instead of `$payment` if you want.

### Create Mandate
```php
$payment->mandate()->create( $firstPaymentDate, $frequency, $payerReferenceNumber, $requestType, $startRangeOfDays, $endRangeOfDays, $expiryDate, $amount, $merchantInvoiceNumber, $intent, $currency );

or 

$payment->createMandate( $firstPaymentDate, $frequency, $payerReferenceNumber, $requestType, $startRangeOfDays, $endRangeOfDays, $expiryDate, $amount, $merchantInvoiceNumber, $intent, $currency );
```
`$firstPaymentDate`, `$frequency`, `$payerReferenceNumber`, `$requestType` required.

### Execute Mandate
```php
$payment->mandate()->execute( $paymentId );

or 

$payment->executeMandate( $paymentId );
```
you can get `$paymentId` after [create mandate](https://github.com/Shipu/bkash/wiki/Payment-Mandate#create-mandate) call.

### Query Mandate
```php
$payment->mandate()->query( $mandateId );

or 

$payment->queryMandate( $mandateId );
```
you can get `$mandateId` after [execute mandate](https://github.com/Shipu/bkash/wiki/Payment-Mandate#execute-mandate) call.

### Cancel Mandate
```php
$payment->mandate()->cancel( $mandateId );

or 

$payment->cancelMandate( $mandateId );
```
you can get `$mandateId` after [execute mandate](https://github.com/Shipu/bkash/wiki/Payment-Mandate#execute-mandate) call.

[← Payment Api](https://github.com/Shipu/bkash/wiki/Payment) | [Checkout Payout →](https://github.com/Shipu/bkash/wiki/Checkout-Payout)
