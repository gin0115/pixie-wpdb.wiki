
# Order By JSON

It is possible to order a query by a single or multiple values. The basic `arrow selectors` will not do any casting of the data value and treat as a basic string value. This can be controlled using the following flags.

**orderByJson**( $column,  $jsonColumns, $direction )   
`@param string|Raw           $column      The Database column holding JSON document`  
`@param string|string[]|Raw  $jsonColumns Either single column, array of nodes or raw expression`  
`@param string $direction Direction `'ASC'` or `'DESC'`.`   
`@return QueryBuildHandler`


| id      | title | metaData | 
| ----------- | ----------- |----------- |
| 1 | Some Tile| {"stats":{"likes":450, "dislikes":5}}|
| 2 | Foo Bar| {"stats":{"likes":45, "dislikes":500}}|
| 3 | Words| {"stats":{"likes":85463, "dislikes":785}}|
| 4 | Examples | {"stats":{"likes":45, "dislikes":45}}|

```php
$builder
    ->orderByJson('metaData',['stats','likes'], 'DESC')
    ->orderByJson('metaData',['stats','dislikes'], 'ASC')
```