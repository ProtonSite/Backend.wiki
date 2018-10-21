Please read the [Setup](./ProtonDB:-Setup) page before continuing or the code described on this page will not work.

## Delete Record

The `delete()` method takes 2 parameters, a String for the table name, and an optional Key => Value array of fields and values to limit what records get deleted.

```php
// Delete All Records
$delete = $db->delete('table');

// Delete Only Some Records
$delete = $db->delete('table', ['field_column' => 'delete_me']);
```

A boolean is returned to indicate the success or failure of records being deleted.

```php
if( $delete ) {
    // Deleted
} else {
    // Not Deleted
}
```