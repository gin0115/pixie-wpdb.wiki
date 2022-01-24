**Basic Examples**
The query below returns the (first) row where id = 3, null if no rows.

```PHP
$row = QB::table( 'my_table' )->find(3);
```

Access your row like, `echo $row->name` . If your field name is not `id` then pass the field name as second parameter `QB::table( 'my_table' )->find(3, 'person_id' );` .

The query below returns the all rows where name = 'Sana', null if no rows.

```PHP
$result = QB::table( 'my_table' )->findAll( 'name', 'Sana' );
```

The query below will either return the row or throw a `Pixie\Exception` if no result found.

```PHP
$result = QB::table( 'my_table' )->findOrFail( 'name', 'Mark' );
```

# Table

You **must** use `table()` method before every query, except raw `query()` .

## Single

```PHP
QB::table( 'mytable1' );
```

## Multiple

To select from multiple tables you can use the variadic nature of the method

```PHP
QB::table( 'mytable1', 'mytable2' );
```

With alias 

```PHP
QB::table( Raw::val( 'mytable1 AS t1' ), Raw::val( 'mytable2 AS t2' ) );
```

> Support for array `['table' => 'alias']` alias's coming soon

## Raw/Expression

It is possible to define a table using a `Raw` instance, this allows for basic expression such as counting (we have a wrapper for this too)

```php
QB::table( new Raw( '(SELECT * FROM table WHERE col = %s) as count' ), ['a'] )
    ->select( Raw::val( 'COUNT(*) AS field' ) )
    ->get();
```

This would generate the follow query

```sql
SELECT COUNT(*) AS field FROM (SELECT * FROM table WHERE col = 'a' ) as count
```

## Sub Queries

It is also possible to create a sub query to use as the "table".

```php
// Create an instance of a builder (static method not suitable)
$builder = new QueryBuilderHandler();

// Create the sub query
$sub_query = $builder
    ->table( 'table' )
    ->where( 'col', Binding::string( 'a' ) );

// Put it all together
$count = $builder
    ->table( $builder->subQuery( $sub_query, 'count' ) )
    ->select( Raw::val( 'COUNT(*) AS field' ) )
    ->first();
```    

# Select
```PHP
$query = QB::table( 'my_table' )->select( '*' );
```

## Multiple Selects

```PHP
->select( 'mytable.myfield1', 'mytable.myfield2', 'another_table.myfield3' );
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

# Fetch Results

Once you have built your queries conditions (see Where & Join), you can retrieve your results.

## Get All

Return all results as an array of either arrays of object (see Return Type).

```PHP
$results = QB::table('my_table')->where('name', '=', 'Sana')->get();
```

You can loop through it like:

```PHP
foreach ($results as $row) {
    echo $row->name;
}
```

## Get First

```PHP
$query = QB::table('my_table')->where('name', '=', 'Sana');
$row = $query->first();
```

Returns the first row, or null if there is no record. Using this method you can also make sure if a record exists. Access these like `echo $row->name` .

## Aggregates

It is possible to get a 

### Count

```PHP
$query = QB::table('my_table')->where('name', '=', 'Sana');
$query->count();
```

This will return a count of the number of row returned by the query.

### Average

```PHP
$avg = QB::table('players')
    ->select('team','goals')
    ->where('team', '=', 'united')
    ->average('goals');
```

Would return the average number of goals scored for each player. Passing a field which doest exist will result in an exception being thrown.

### Min

```PHP
$min = QB::table('order_items')
    ->where('sku', '=', 'foo')
    ->min('qty');
```

Would return the lowest qty from any order item with a sku of foo

### Max

```PHP
$min = QB::table('order_items')
    ->where('sku', '=', 'foo')
    ->max('qty');
```

Would return the hightest qty from any order item with a sku of foo

### Sum

```PHP
$min = QB::table('players')
    ->where('team', '=', 'united')
    ->sum('goals');
```

Would return the total goals scored by players of united.

## Find

```php
$user = QB::table('players')->find(45);
```

Attempts to find the player with an `id` of 45. A second parameter can be passed, to set the column.

```php
$user = QB::table('players')->find(45, 'player_id');
```

Will either return a matching player or null for no results found.

## Find All

```php
$united_players = QB::table('players')->findAll('team', 'united');
```

This is a shortcut for `->where('team', '=', 'united')->get()`

## Find or Fail

```php
$user = QB::table('players')->findOrFail(45, 'player_id');
```

Unlike the regular `find()` , this will throw an exception if no result found.

# Order & Group By

You can group and order by a mixture of values

## Order By

It is possible to order the results by single or multiple columns in either direction. 

### Single Column

```php
// ASC Direction by default.
QB::table('my_table')
    ->orderBy('created_at');

// You can change direction using.
QB::table('my_table')
    ->orderBy(['created_at' => 'DESC'])

// If you wish to use a Raw expression, you can set the direction using the
// default direction.
QB::table('my_table')
    ->orderBy(new Raw('column = %s',['foo']), 'DESC')
// ORDER BY column = 'foo' DESC

// Order by JSON
QB::table('my_table')
    ->orderBy(['jsonData->post_data->upvotes' => 'DESC'])
    ->orderBy(['jsonData->post_data->downvotes' => 'ASC'])
```
> Additional `orderByJson()` docs can be [found here](https://github.com/gin0115/pixie-wpdb/wiki/Json#order-by-json)

### Multiple Columns

```php
// ASC Direction by default.
$results = QB::table('my_table')
    ->orderBy(['points','goals']);
```

This would sort by points, then by goals. 

```php

$query = QB::table('my_table')->orderBy('points', 'DESC');
if(1==1){
    $query->orderBy('goals', 'DESC');
}
$results = $query->get();
```

This allows adding additional sorting rules conditionally.

# Offset & Limit
