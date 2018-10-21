Manage your databases with ease.

Currently it only supports `MYSQL`, but I may extend this in the future.

Requirements: PHP-PDO

## Installation and Initialization

Add the following use statement to your public `index.php` file.

```php
use ProtonSite\ProtonDB;
```

Constructor accepts one parameter, a Key => Value array with connection details. Keys must be `host`, `user`, `pass`, and `name` in any order. There is also an optional `port`.

```php
$db = new ProtonDB([
    'host' => 'db.example.com',
    'user' => 'someone',
    'pass' => 'LetMeIn',
    'name' => 'protonsite'
]);
```