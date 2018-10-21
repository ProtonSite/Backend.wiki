Please read the [Setup](./ProtonDB:-Setup) page before continuing or the code described on this page will not work.

## Insert Record
The `insert()` method takes 2 parameters, a String for the table name, and an array of Key => Value pairs for the columns/fields you wish to insert.

```php
$insert = $db->insert('users', [
    'username' => $username,
    'password' => $password,
    'fullname' => $fullname
]);
```

A boolean will be returned indicating whether the record was inserted or not.

```php
// Check if record was inserted.
if( $insert ) {
    // Success
} else {
    // Failed
}
```