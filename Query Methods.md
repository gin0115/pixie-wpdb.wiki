

# table()

It is possible to select single values (either inner object/array or just values) from within JSON documents.

```php
/**
 * @param string|Raw  $table  Each table name used  
 * @return QueryBuildHandler
 */
public function table(...$table): QueryBuilderHandler
```

**Usage**
```php
// Assign multiple tables in a single call
$builder->table('foo', 'bar', 'baz')->get()

// As multiple calls.
$builder
    ->table('foo')
    ->table('bar')
    ->table('baz')
    ->get()

  // These would both result in 
  "SELECT * FROM foo, bar, baz"

// With alias
$builder->table('foo as f')->get()
"SELECT * FROM foo as f"

// This also works with defined prefix in connection.
# with 'p_' as a prefix
$builder->table('foo as f')->get()
"SELECT * FROM p_foo as f"
```

---