# Value Bindings
Under the hook Pixie WPDB uses WPDB and all queries are passed through WPDB::prepare(). Out of the box, Pixie has no idea what type a value should be treated as. So to help with this we have added `Bindings`, this takes inspiration from how PDO handles this.

**IF YOU CHOOSE NOT TO USE BINDINGS, THE TYPE USED BY WPDBN::prepare() WILL BE ASSUMED BASED ON THE VALUE PASSED**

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
| As Static Method      | Type (string) | Type (constant) | Placeholder |
| ----------- | ----------- |----------- |----------- |
| `Binding::asString($val)` | `string` | `Binding::STRING` | `%s`|
| `Binding::asInt($val)` | `int` | `Binding::INT` | `%d`|
| `Binding::asFloat($val)` | `float` | `Binding::FLOAT` | `%f`|
| `Binding::asBool($val)` | `bool` | `Binding::BOOL` | `%d`|
| `Binding::asRaw($val)` | `raw` | `Binding::RAW` | n/a|
| `Binding::asJson($val)` | `json` | `Binding::JSON` | `%s`|

> If you using `new Binding($val, $type)`, it is advised to the constant, over the string value.

All `Raw` values will see this cast as a Raw with no binding and acts a shortcut to `new Raw($expression, [])`

**Example**  
Each of these examples would result in the same outcome.
```php
new Binding($value, 'string');
new Binding($value, Binding::STRING);
Binding::asString($value);

