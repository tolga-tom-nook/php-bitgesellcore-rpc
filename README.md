# php-bitgesellcore-rpc

PHP JSON-RPC client for Bitgesell Core, based on Guzzle.

## Installation

```bash
composer require naftalimurgor/php-bitgesellcore-rpc
```

## Basic usage

```php
<?php

use naftalimurgor\Bitgesell\Client;

$client = new Client([
    'scheme' => 'http',
    'host' => '127.0.0.1',
    'port' => 8332,
    'user' => 'rpcuser',
    'password' => 'rpcpassword',
]);

$info = $client->request('getblockchaininfo');

print_r($info->result());
```

A DSN string can also be used:

```php
$client = new Client('http://rpcuser:rpcpassword@127.0.0.1:8332');
```

## Wallet-scoped requests

```php
$response = $client
    ->wallet('default')
    ->request('getwalletinfo');
```

## Async requests

```php
$client->requestAsync('getblockcount', [], function ($response) {
    echo $response->result();
});

$client->wait();
```

## Tests

Install development dependencies, then run PHPUnit:

```bash
composer install
vendor/bin/phpunit
```

## Notes

- This package targets Bitgesell Core JSON-RPC endpoints.
- The Composer package metadata and PSR-4 namespaces are aligned to `naftalimurgor\\Bitgesell`.
