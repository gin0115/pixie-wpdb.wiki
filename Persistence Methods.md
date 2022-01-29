
While this library is mostly aimed at writing complex queries more cleanly, you it also has a series of methods for adding/editing and removing rows from a table.

# insert()
```php
/**
 * @param array<int|string, mixed|mixed[]> $data either key=>value array for single or array of arrays for bulk
 *
 * @return int|int[]|mixed|null can return a single row id, array of row ids, null (for failed) or any other value short circuited from event
 */
public function insert($data)
```
You can add either single rows or groups of rows.

**Single Row**
```php
// Using un prepared values.
$id = QB::table('foo')->insert(['col1' => 'val1', 'col2' => 'val2']);
var_dump($id); // This would return the primary key for the row entered.

// Using bindings to ensure values are passed through wpdb::prepare()
$id = QB::table('foo')->insert([
    'col1' => Binding::asString($val1), 
    'col2' => new Binding($val2, Binding::STRING)
]);
// INSERT INTO foo (col1,col2) VALUES ('$val1','$val2')


// You can also pass in RAW values if you need to call MYSQL functions or constants.
$id = QB::table('foo')->insert([
    'col1' => Raw::val('NOW()'), 
    'col2' => new Raw('CURRENT_TIMESTAMP')
]);
// INSERT INTO foo (col1,col2) VALUES (NOW(),CURRENT_TIMESTAMP)
```

## insertOnDuplicateKey()

It is possible to make of `ON DUPLICATE KEY UPDATE` to handle attempting to create a value in which any `KEY(PRIMARY or UNIQUE)` already exists.
```php
 /**
 * @param array<string, mixed> $data
 * @return QueryBuilderHandler
 */
public function onDuplicateKeyUpdate(array $data): QueryBuilderHandler
```

**DB**
| id | email | counter |
| --- |---|---|
|1 | me@me.com | 5|
|2 | you@you.com | 15|

id = **PRIMARY KEY**   
email = **UNIQUE KEY** 

**example**
```php
// Add to counter
$count = 5;

QB::table('mock_unique')
    ->onDuplicateKeyUpdate([
        'email' => 'me@me.com',
        'counter' => (QB::table('mock_unique')->find('me@me.com', 'email')->counter + $count)
    ])
    ->insert([
        'email' => 'me@me.com',
        'counter' => $count
    ]);

// RESULT :: {id: 1, email: 'me@me.com', counter: 15}
```
> In the above example, as me@me.com is already in the DB (with email as unique column), we add 5 to current count, not set it as 5.
# update()

# updateOrInsert()

# delete()