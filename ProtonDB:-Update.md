Please read the [Setup](./ProtonDB:-Setup) page before continuing or the code described on this page will not work.

## Update Record

The `update()` method takes 3 parameters, a String for the table name, a Key => Value array of fields/columns to update with their updated values, and an optional Key => Value array of fields/columns and their values to limit what rows get updated, similar to the MYSQL WHERE clause.

```php
// Example
$update = $db->update('table', [
    'column_field' => 'new_value'
]);

// Example with Limitation
$update = $db->update('table', [
    'column_field' => 'new_value'
], [
    'limit_field' => 'limit_value'
]);
```

A boolean will be returned indicating the success or failure of the record being updated.

```php
// Check if record was updated.
if( $update ) {
    // Updated
} else {
    // Not Updated
}
```