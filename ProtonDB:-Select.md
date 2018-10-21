Please read the [Setup](./ProtonDB:-Setup) page before continuing or the code described on this page will not work.

## Select
Perform a select operation with the database by calling select(). It takes 2 mandatory parameters and one optional parameter, array of fields/columns to select (just put a * for all), table name as a string, and optionally a Key => Value array containing fields and their values for a WHERE clause to narrow down results.

```php
// Select All Fields from Table
$results = $db->select(['*'], 'table');

// Select only Some Fields and Limit to only Matching Results
$results = $db->select(['select_this', 'select_that'], 'table', ['match_this' => 'match_that']);
```

The select() method will return a Key => Value array of results. Use PHP's count() method to find out how many have returned.

```php
// Check if any records were returned.
if( count( $results ) >= 1 ) {
    // Loop through all the records.
    foreach( $records as $record ) {
        // Display the values of the collumns/fields returned in the record.
        echo $record['first_name'] . " " . $record['last_name'];
    }
}