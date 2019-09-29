This package is required some configurations and **bkash will provide when merchant on-boarding.**

## Create Tokenized Api Instance
```php
use Shipu\Bkash\Managers\Tokenized;
use Shipu\Bkash\Enums\BkashKey;

$tokenizedConfig = [
    BkashKey::SANDBOX       => true/false,
    BkashKey::VERSION       => "v1.2.0-beta",
    BkashKey::APP_KEY       => "your app key",
    BkashKey::APP_SECRET    => "your app secret",
    BkashKey::USER_NAME     => "you user name",
    BkashKey::PASSWORD      => "your password",
    BkashKey::CALL_BACK_URL => "your call back url where you can write your logic",
];

$tokenized = new Tokenized($tokenizedConfig);
```

## Create Checkout Api Instance
```php
use Shipu\Bkash\Managers\Checkout;
use Shipu\Bkash\Enums\BkashKey;

$checkoutConfig = [
    BkashKey::SANDBOX       => true/false,
    BkashKey::VERSION       => "v1.2.0-beta",
    BkashKey::APP_KEY       => "your app key",
    BkashKey::APP_SECRET    => "your app secret",
    BkashKey::USER_NAME     => "you user name",
    BkashKey::PASSWORD      => "your password",
    BkashKey::SANDBOX_SCRIPT => "your sandbox script url"
    BkashKey::PRODUCTION_SCRIPT => "your production script url",
];

$checkout = new Checkout($checkoutConfig);
```

## Create Direct Payment Api Instance
```php
use Shipu\Bkash\Managers\Payment;
use Shipu\Bkash\Enums\BkashKey;

$paymentConfig = [
    BkashKey::SANDBOX       => true/false,
    BkashKey::VERSION       => "v1.2.0-beta",
    BkashKey::APP_KEY       => "your app key",
    BkashKey::APP_SECRET    => "your app secret",
    BkashKey::USER_NAME     => "you user name",
    BkashKey::PASSWORD      => "your password"
];

$payment = new Payment($paymentConfig);
```

## Try with other way
```php
use Shipu\Bkash\Enums\BkashKey;
use Shipu\Bkash\Enums\BkashSubDomainType;
use Shipu\Bkash\Managers\Tokenized;
use Shipu\Bkash\Managers\Checkout;
use Shipu\Bkash\Managers\Payment;

$config = [
    BkashSubDomainType::TOKENIZED => [
        BkashKey::SANDBOX       => true/false,
        BkashKey::VERSION       => "v1.2.0-beta",
        BkashKey::APP_KEY       => "your app key",
        BkashKey::APP_SECRET    => "your app secret",
        BkashKey::USER_NAME     => "you user name",
        BkashKey::PASSWORD      => "your password",
        BkashKey::CALL_BACK_URL => "your call back url where you can write your logic",
    ],
    BkashSubDomainType::CHECKOUT => [
        BkashKey`::SANDBOX       => true/false,
        BkashKey::VERSION       => "v1.2.0-beta",
        BkashKey::APP_KEY       => "your app key",
        BkashKey::APP_SECRET    => "your app secret",
        BkashKey::USER_NAME     => "you user name",
        BkashKey::PASSWORD      => "your password",
        BkashKey::SANDBOX_SCRIPT => "your script url",
        BkashKey::PRODUCTION_SCRIPT => "your production script url (bkash will provide when on-boarding)",
    ],
    BkashSubDomainType::PAYMENT => [
        BkashKey::SANDBOX       => true/false,
        BkashKey::VERSION       => "v1.2.0-beta",
        BkashKey::APP_KEY       => "your app key",
        BkashKey::APP_SECRET    => "your app secret",
        BkashKey::USER_NAME     => "you user name",
        BkashKey::PASSWORD      => "your password"
    ]
];

$tokenized = new Tokenized($config[BkashSubDomainType::TOKENIZED]);
$checkout = new Checkout($config[BkashSubDomainType::CHECKOUT]);
$payment = new Payment($config[BkashSubDomainType::PAYMENT]);
```

## Save Or Modify Token
```php
use Shipu\Bkash\Managers\Tokenized;
use Shipu\Bkash\Apis\Tokenized\TokenizedBaseApi;
use Shipu\Bkash\Enums\BkashKey;

$tokenizedConfig = [
    BkashKey::SANDBOX       => true,
    BkashKey::VERSION       => "v1.2.0-beta",
    BkashKey::APP_KEY       => "your app key",
    BkashKey::APP_SECRET    => "your app secret",
    BkashKey::USER_NAME     => "you user name",
    BkashKey::PASSWORD      => "your password",
    BkashKey::CALL_BACK_URL => "your call back url where you can write your logic",
    BkashKey::TOKEN         => function ( $config ) {
        $tokenApi = new TokenizedBaseApi($config);
        $grandToken = $tokenApi->grantToken();
        
        $token = $grandToken()->id_token;
        
        // you can save or modify token.

        return $token; // return token.
    }
];

$tokenized = new Tokenized($tokenizedConfig);
```

Checkout and Payment token configuration same as Tokenized api.

If you set `BkashKey::TOKEN` is `null` then all api needs to call grant token api.

#### Enum Mapping
For general knowledge.

**Bkash key**
```php
use Shipu\Bkash\Enums\BkashKey;

BkashKey::TOKEN             <=> "token";
BkashKey::SANDBOX           <=> "sandbox";
BkashKey::VERSION           <=> "version";
BkashKey::APP_KEY           <=> "app_key";
BkashKey::APP_SECRET        <=> "app_secret";
BkashKey::USER_NAME         <=> "username";
BkashKey::PASSWORD          <=> "password";
BkashKey::CALL_BACK_URL     <=> "callbackURL";
BkashKey::SANDBOX_SCRIPT    <=> "sandbox_script";
BkashKey::PRODUCTION_SCRIPT <=> "production_script";
```

**Bkash Domain**

```php
use Shipu\Bkash\Enums\BkashSubDomainType;

BkashSubDomainType::CHECKOUT  <=> 'checkout';
BkashSubDomainType::TOKENIZED <=> 'tokenized';
BkashSubDomainType::PAYMENT   <=> 'direct';
```

[← Installation](https://github.com/Shipu/bkash/wiki/Installation) | [Tokenized Api →](https://github.com/Shipu/bkash/wiki/Tokenized)
