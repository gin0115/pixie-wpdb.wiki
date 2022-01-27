# Sub Queries

It is also possible to create a sub query to use as the "table".

```php
// Create an instance of a builder (static method not suitable)
$builder = new QueryBuilderHandler();

// Create the sub query
$sub_query = $builder
    ->table( 'table' )
    ->where( 'col', Binding::asString( 'a' ) );

// Put it all together
$count = $builder
    ->table( $builder->subQuery( $sub_query, 'count' ) )
    ->select( Raw::val( 'COUNT(*) AS field' ) )
    ->first();
```    

# Grouped Where

# Grouped Join
