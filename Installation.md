Go to terminal and run this command

```shell
composer require shipu/bkash
```

Wait for few minutes. Composer will automatically install this package for your project.

### For Laravel

Below **Laravel 5.5** open `config/app` and add this line in `providers` section

```php
Shipu\Bkash\BkashServiceProvider::class,
```

For Facade support you have add this line in `aliases` section.

```php
'Tokenized'   =>  Shipu\Bkash\Facades\Tokenized::class,
'Checkout'   =>  Shipu\Bkash\Facades\Checkout::class,
'Payment'   =>  Shipu\Bkash\Facades\Payment::class,
```

Then run this command

```shell
php artisan vendor:publish --provider="Shipu\Bkash\BkashServiceProvider"
```

After vendor publish update your `.env` . ENV keys [example](https://github.com/Shipu/bkash-example/blob/master/.env.example).

Don't worry dear it's also supported in laravel 5, 6 ,7 and more.

### For PHP

Go to terminal and run this command. 

```shell
composer require vlucas/phpdotenv
```

[← Home](https://github.com/Shipu/bkash/wiki/Home) | [Configuration →](https://github.com/Shipu/bkash/wiki/Configuration)
