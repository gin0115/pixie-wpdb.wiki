

# table()
> Also includes `from()`

This not only allows for the defining of which table(s) will be the start of our query but also the start of a new query

> **ALL NEW QUERIES MUST START WITH `table()`**

If you wish to add additional tables to the query, please use `from()` which follows the same parameters as `table()`

```php
/**
 * @param string|Raw  $table  Each table name used  
 * @return QueryBuildHandler
 */
public function table(...$table): self
```

**Usage**
```php
// Assign multiple tables in a single call
$builder->table('foo', 'bar', 'baz')->get();

// As multiple calls.
$builder->table('foo')
    ->from('bar')
    ->from('baz', 'daz')
    ->get();

// These would both result in 
"SELECT * FROM foo, bar, baz, 'daz'"

// With table alias
$builder->table('foo AS f')->get();
"SELECT * FROM foo AS f"

// This also works with defined prefix in connection.
# with 'p_' as a prefix
$builder->table('foo AS f')->get();
"SELECT * FROM p_foo AS f"
```

---

# select()

Used to specify the columns of data to return. 

> Defaults to '*' if not set

```php
/**
 * @param string[]|string|Raw  $field  Fields to be selected. 
 * @return QueryBuildHandler
 */
public function select(...$field): self
```
```PHP
// Single column
QB::table( 'my_table' )->select( 'id' );
"SELECT id FROM my_table"

// Multiple
QB::from('foo')->select( 'mytable.myfield1', 'mytable.myfield2', 'another_table.myfield3' );
"SELECT mytable.myfield1, mytable.myfield2, another_table.myfield3 FROM foo"

// With Alias
QB::table( 'my_table' )->select( ['userID' => 'id', 'parentUserID' => 'parent'] );
"SELECT userID AS id, parentUserID AS parent from my_table"
```

Using select method multiple times `select( 'a' )->select( 'b' )` will also select `a` and `b` . Can be useful if you want to do conditional selects (within a PHP `if` ).

```PHP
$builder = QB::table('foo')->select('colA');
if(thing()){
    $builder->select('colB');
}
```

## Select Alias

```php
QB::table('foo')->select(['column'=>'alias'])
```

This would result in `SELECT column as alias` as part of the query.

## Select JSON

There are 2 ways to express selecting a value from within a stored JSON object.  
 `{"someKey": "someValue","someArray":[1,2,3], "someObj":{"a":"apple","b":"banana"}}`

**Using Laravel style selectors.**

```php
QB::table('foo')->select(['column->someObj->a' => 'jsonAlias'])
```

This would return results with `{jsonAlias => "apple"}`

To access arrays values use `->select(['column->someArray[1]' => 'jsonAlias'])`

> Please note using Laravel style selectors without an alias, will result in an exception being thrown. example `->select( 'column->someObj->a' )`

**Using selectJson() helper**

```php
QB::table('foo')->selectJson( 'column', ['someObj', 'a'], 'jsonAlias' )
```

This would return results with `{jsonAlias => "apple"}`

> If no alias is passed, the column value will be set as `json_a` . The last selector is prepended with `json_`

**Example **
`->selectJson( 'column', ['someObj', 'a'])` would return `{json_a => "apple"}`

## Select Distinct

```PHP
QB::table('foo')->selectDistinct( 'mytable.myfield1', 'mytable.myfield2');
```

Adds DISTINCT to the select query `SELECT DISTINCT mytable.myfield1, mytable.myfield2`