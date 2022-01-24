
# Order By JSON

It is possible to order a query by a single or multiple values. The basic `arrow selectors` will not do any casting of the data value and treat as a basic string value. This can be controlled using the following flags.

**orderByJson**( $column,  $jsonColumns, $direction )   
```php
@param string|Raw           $column      The Database column holding JSON document  
@param string|string[]|Raw  $jsonColumns Either single column, array of nodes or raw expression  
@param string               $direction   Direction 'ASC' or 'DESC'.   
@return QueryBuildHandler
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

  0 => {
    "id": "3",
    "string": "Words",
    "jsonCol": "{"stats":{"likes":85463,"dislikes":785}}"
  }
  1 => {
    "id": "1",
    "string": "Some Tile",
    "jsonCol": "{"stats":{"likes":450,"dislikes":5}}"
  }
  2 => {
    "id": "4",
    "string": "Examples",
    "jsonCol": "{"stats":{"likes":45,"dislikes":14}}"
  }
  3 => {
    "id": "2",
    "string": "Foo Bar",
    "jsonCol": "{"stats":{"likes":45,"dislikes":500}}"
  }


```
