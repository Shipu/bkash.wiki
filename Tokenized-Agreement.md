
#### Create Agreement
```php
$payerReference = 'your payerReference';
$callbackUrl = 'merchant callback url';

$agreement = $tokenized->agreement()->create($payerReference, $callbackUrl);

or 

$agreement = $tokenized->createAgreement($payerReference, $callbackUrl);
```
`$callbackUrl` optional.

#### Execute Agreement
```php
$paymentId = 'you can get paymentId after create agreement api call';

$agreement = $tokenized->agreement()->execute($paymentId);

or 

$agreement = $tokenized->executeAgreement($paymentId);
```

#### Agreement Status
```php
$agreementId = 'you can get agreementId after execute agreement api call';

$agreement = $tokenized->agreement()->status($agreementId);

or 

$agreement = $tokenized->statusAgreement($agreementId);
```

#### Cancel Agreement
```php
$agreementId = 'you can get agreementId after execute agreement api call';

$agreement = $tokenized->agreement()->cancel($agreementId);

or 

$agreement = $tokenized->cancelAgreement($agreementId);
```
