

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