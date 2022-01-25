

# table()
> Also includes `from()`

This not only allows for the defining of which table(s) will be the start of our query but also the start of a new query

## from()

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
> Also includes `selectDistinct()`

Used to specify the columns of data to return. 

> Defaults to '*' if not set

```php
/**
 * @param string[]|string|Raw  $field  Fields to be selected. 
 * @return QueryBuildHandler
 */
public function select(...$field): self
```
**Usage**
```PHP
// Single column
QB::table( 'my_table' )->select( 'id' );
"SELECT id FROM my_table"

// Single Column from within JSON Document
QB::table('foo')->select(['column->someObj->a' => 'jsonAlias']);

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
> [related selectJson() docs](Json%20Methods#selectjson)
## selectDistinct()
```php
/**
 * @param string[]|string|Raw  $field  Fields to be selected. 
 * @return QueryBuildHandler
 */
public function selectDistinct(...$field): self
```

```PHP
QB::table('foo')->selectDistinct( 'mytable.myfield1', 'mytable.myfield2');
```

Adds DISTINCT to the select query `SELECT DISTINCT mytable.myfield1, mytable.myfield2`

# get()

Once you have built your queries conditions (see Where & Join), you can retrieve your results.

```php
/**
 * @return array<mixed,mixed>|null
 */
public function get()
```
**Usage**
```PHP
$results = QB::table('my_table')->where('name', '=', 'Sana')->get();
// You can loop through it like:
foreach ($results as $row) {
    echo $row->name;
}
```

## first()
```php
/**
 * @return array<mixed,mixed>|object|null
 */
public function first()
```
**Usage**
```PHP
$query = QB::table('my_table')->where('name', '=', 'Sana');
$row = $query->first();
```
Returns the first row, or null if there is no record. Using this method you can also make sure if a record exists. Access these like `echo $row->name` .

# find()

Acts a shortcut for a simple WHERE condition, with a single result. By default assumes 'id' field, but can be set to any

```php
/**
 * @return array<mixed,mixed>|object|null
 */
public function find($value, $fieldName = 'id')
```
**Usage**
```PHP
$user = QB::table('users')->find(12);
"SELECT * FROM users WHERE id = 12 LIMIT 1"

$user = QB::table('users')->find(12, 'userId');
"SELECT * FROM users WHERE userId = 12 LIMIT 1"
```

## findAll()

Same as `find()` but not limited to the first row.
```php
/**
 * @return array<mixed,mixed>|object|null
 */
public function findAll($value, $fieldName = 'id')
```
**Usage**
```PHP
$user = QB::table('users')->findAll(12);
"SELECT * FROM users WHERE id = 12"

$user = QB::table('users')->findAll(12, 'userId');
"SELECT * FROM users WHERE userId = 12"
```

## findOrFail()

A version of `find()` that will throw an exception if no result found.

# count()

This will return a count of the number of row returned by the query.
```PHP
$query = QB::table('my_table')->where('name', '=', 'Sana');
$query->count();
```


## average()

```PHP
$avg = QB::table('players')
    ->select('team','goals')
    ->where('team', '=', 'united')
    ->average('goals');
```

Would return the average number of goals scored for each player. Passing a field which doest exist will result in an exception being thrown.

## min()

```PHP
$min = QB::table('order_items')
    ->where('sku', '=', 'foo')
    ->min('qty');
```

Would return the lowest qty from any order item with a sku of foo

## max()

```PHP
$min = QB::table('order_items')
    ->where('sku', '=', 'foo')
    ->max('qty');
```

Would return the hightest qty from any order item with a sku of foo

## sum()

```PHP
$min = QB::table('players')
    ->where('team', '=', 'united')
    ->sum('goals');
```

Would return the total goals scored by players of united.