**Basic Examples**
The query below returns the (first) row where id = 3, null if no rows.
```PHP
$row = QB::table('my_table')->find(3);
```
Access your row like, `echo $row->name`. If your field name is not `id` then pass the field name as second parameter `QB::table('my_table')->find(3, 'person_id');`.

The query below returns the all rows where name = 'Sana', null if no rows.
```PHP
$result = QB::table('my_table')->findAll('name', 'Sana');
```
The query below will either return the row or throw a `Pixie\Exception` if no result found.
```PHP
$result = QB::table('my_table')->findOrFail('name', 'Mark');
```

# Table
You **must** use `table()` method before every query, except raw `query()`.


To select from multiple tables you can use the variadic nature of the method
```PHP
QB::table('mytable1', 'mytable2');
```


# Select
```PHP
$query = QB::table('my_table')->select('*');
```

## Multiple Selects
```PHP
->select('mytable.myfield1', 'mytable.myfield2', 'another_table.myfield3');
```

Using select method multiple times `select('a')->select('b')` will also select `a` and `b`. Can be useful if you want to do conditional selects (within a PHP `if`).

## Select Alias
```php
->select(['column'=>'alias'])
```
This would result in `SELECT column as alias` as part of the query.

## Select JSON
There are 2 ways to express selecting a value from within a stored JSON object.  
`{"someKey": "someValue","someArray":[1,2,3], "someObj":{"a":"apple","b":"banana"}}`

**### **Using Laravel style selectors.**
```php
->select(['column->someObj->a' => 'jsonAlias'])
```
This would return results with `{jsonAlias => "apple"}`  
To access arrays values use `->select(['column->someArray[1]' => 'jsonAlias'])`

> Please note using Laravel style selectors without an alias, will result in an exception being thrown. example `->select('column->someObj->a')`

**Using selectJson() helper**
```php
->selectJson('column', ['someObj', 'a'], 'jsonAlias')
```
This would return results with `{jsonAlias => "apple"}`  

> If no alias is passed, the column value will be set as `json_a`. The last selector is prepended with `json_`   
**Example **
`->selectJson('column', ['someObj', 'a'])` would return `{json_a => "apple"}`

## Select Distinct
```PHP
->selectDistinct(array('mytable.myfield1', 'mytable.myfield2'));
```
