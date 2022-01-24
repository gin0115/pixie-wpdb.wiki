Along side the ability to traverse and work with JSON documents using the Laravel style _arrow selectors_. We also have a collection of JSON helper methods, these allow for more complex functionality, while increasing readability.

# selectJson()

It is possible to select single values (either inner object/array or just values) from within JSON documents.

```php
/**
 * @param string|Raw           $column      The Database column holding JSON document  
 * @param string|string[]|Raw  $jsonColumns Either single column, array of nodes or raw expression  
 * @param string               $alias       Sets the 'AS Alias'   
 * @return QueryBuildHandler
 */
public function selectJson($column, $jsonColumns, $alias): static
```

**DB Table**
| id      | title | authorData | 
| ----------- | ----------- |----------- |
| 1 | 5 Easy Rules Of Tree | {"data":{"author_id":12, "author_name":"Sam"}}|
| 2 | The Death Of Lard| {"data":{"author_id":42, "author_name":"James"}}|
| 3 | Is Bacon Still Relevant?| {"data":{"author_id":12, "author_name":"Sam"}}|
| 4 | The Miracle Of Sponge | {"data":{"author_id":24, "author_name":"Jane"}}|

**Usage**
```php
$builder->table('foo')
    ->select('id', 'title')
    ->selectJson('authorData',['data','author_name'], 'author')
    ->get()
```
```php
  0 => {id: 1, title: "5 Easy Rules Of Tree", author: "Sam"},
  1 => {id: 2, title: "The Death Of Lard", author: "James"},
  2 => {id: 3, title: "Is Bacon Still Relevant?", author: "Sam"},
  3 => {id: 4, title: "The Miracle Of Sponge", author: "Jane"}
```
---

# whereJson() & orWhereJson()

It is possible to select single values (either inner object/array or just values) from within JSON documents. Like the regular `where()` method, this will join using `AND`.

```php
/**
 * @param string|Raw          $key      The database column which holds the JSON value
 * @param string|Raw|string[] $jsonKey  The json key/index to search
 * @param string|mixed|null   $operator Can be used as value, if 3rd arg not passed
 * @param mixed|null          $value    The value to match to the JSON value
 * @return static
 */
public function whereJson($key, $jsonKey, $operator, $value ): static
```

> It is possible to omit the `$operator` value and it assumed as `=`  

**DB Table**
| id      | title | authorData | 
| ----------- | ----------- |----------- |
| 1 | 5 Easy Rules Of Tree | {"data":{"author_id":12, "author_name":"Sam"}} |
| 2 | The Death Of Lard| {"data":{"author_id":42, "author_name":"James"}} |
| 3 | Is Bacon Still Relevant?| {"data":{"author_id":12, "author_name":"Sam"}} |
| 4 | The Miracle Of Sponge | {"data":{"author_id":24, "author_name":"Jane"}} |

**Usage**
```php
$builder->table('foo')
    ->whereJson('authorData',['data','author_id'], 12)
    ->orWhereJson('authorData',['data','author_id'], 24)
    ->get()
```
**Results**
```php
  0 => {id: 1, title: "5 Easy Rules Of Tree", authorData: {"data":{"author_id":12, "author_name":"Sam"}}},
  1 => {id: 3, title: "Is Bacon Still Relevant?", authorData: {"data":{"author_id":12, "author_name":"Sam"}}}
  1 => {id: 4, title: "The Miracle Of Sponge", authorData: {"data":{"author_id":24, "author_name":"Jane"}}}
```

**orWhereJson()** 

This takes the same values as `whereJson()` but uses `OR` as the joiner. Please see the `WHERE` page for more details.  

---

# orderByJson()

It is possible to order a query by a single or multiple values. The basic `arrow selectors` will not do any casting of the data value and treat as a basic string value. This can be controlled using the following flags.
  
```php
/**
 * @param string|Raw           $column      The Database column holding JSON document  
 * @param string|string[]|Raw  $jsonColumns Either single column, array of nodes or raw expression  
 * @param string               $direction   Direction 'ASC' or 'DESC'.   
 * @return QueryBuildHandler
 */
public function orderByJson($column, $jsonColumns, $direction='ASC'): static
```

**DB Table**
| id      | title | metaData | 
| ----------- | ----------- |----------- |
| 1 | Some Tile| {"stats":{"likes":450, "dislikes":5}}|
| 2 | Foo Bar| {"stats":{"likes":45, "dislikes":500}}|
| 3 | Words| {"stats":{"likes":85463, "dislikes":785}}|
| 4 | Examples | {"stats":{"likes":45, "dislikes":14}}|
**Usage**
```php
$builder->table('foo')
    ->orderByJson('metaData',['stats','likes'], 'DESC')
    ->orderByJson('metaData',['stats','dislikes'], 'ASC')
    ->get()
```
**Results**
```php
  0 => {id: 3, string: "Words", jsonCol:{stats:{likes:85463, dislikes:785}}},
  1 => {id: 1, string: "Some Tile", jsonCol: {stats:{likes:450,dislikes:5}}},
  2 => {id: 4, string: "Examples", jsonCol: {stats:{likes:45,dislikes:14}}}},
  3 => {id: 2, string: "Foo Bar",  jsonCol: {stats:{likes:45,dislikes:500}}}
```
