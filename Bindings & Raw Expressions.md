# Value Bindings
Under the hook Pixie WPDB uses WPDB and all queries are passed through WPDB::prepare(). Out of the box, Pixie has no idea what type a value should be treated as. So to help with this we have added `Bindings`, this takes inspiration from how PDO handles this.

```php
class Binding {}
``` 
There are 2 ways to use bindings, either creating an instance

```php 
// Using new
$builder->table('foo')->where('id', new Binding($variable, 'string'));

// Using static helper
$builder->table('foo')->where('id', Binding::asString($variable));
```
Either of these would result in following being executed.

```php
$statement = $wpdb->prepare( "SELECT * FROM foo WHERE id=%s", [$variable] );
$results = $wpdb->get_results( $statement );
```

**Types**
| static method      | type (string) | type (constant) | placeholder |
| ----------- | ----------- |----------- |----------- |
| `asString` | `string` | `Bindings::STRING` | `%s`|

**Static Methods**
