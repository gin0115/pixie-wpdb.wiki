# Value Bindings
Under the hook Pixie WPDB uses WPDB and all queries are passed through WPDB::prepare(). Out of the box, Pixie has no idea what type a value should be treated as. So to help with this we have added `Bindings`, this takes inspiration from how PDO handles this.

```php
class Binding {}
``` 
There are 2 ways to use bindings, either creating an instance

```php 
$builder->table('foo')->where('id', new Binding($variable, 'string'));

// $query = "SELECT * FROM foo WHERE id=%s"
// $prepared = wpdb->prepare($query, [$variable]);
```