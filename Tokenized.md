# Tokenized

***Create Agreement***
```php
$payerReference = 'your payerReference';
$callbackUrl = 'merchant callback url';

$agreement = $tokenized->agreement()->create($payerReference, $callbackUrl);

or 

$agreement = $tokenized->createAgreement($payerReference, $callbackUrl);
```
`$callbackUrl` optional.
