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

## Select
Perform a select operation with the database by calling select(). It takes 2 mandatory parameters and one optional parameter, array of fields/columns to select (just put a * for all), table name as a string, and optionally a Key => Value array containing fields and their values for a WHERE clause to narrow down results.

Select all fields and records from table protonsite...

```php
$results = $db->select(['*'], 'protonsite');
```

Select from table proton_users, only the first_name and last_name fields, and only the records that have a first_name => John...

```php
$results = $db->select(['first_name', 'last_name'], 'proton_users', ['first_name' => 'John']);
```

The select() method will return a Key => Value array of results. Use PHP's count() method to find out how many have returned.

```php
// Check if any records were returned.
if( count( $results ) >= 1 ) {
    // Loop through all the records.
    foreach( $records as $record ) {
        // Display the values of the collumns/fields returned in the record.
        echo "Found user " . $record['first_name'] . " " . $record['last_name'];
    }
}