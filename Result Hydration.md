# Model Example

```php 
class FooModel {

    protected int $id;
    public string $someValue;
    protected string $someJson;

    public function setId($id): void {
        // This just gives a little protected from being called again
        // faux readonly
        if(null !== $this->id){
            throw new Exception("The id can not be reset");
        }
        $this->id = $id;
    }

    public function setSomeJson($someJson): void {
        // This just gives a little protected from being called again
        // faux readonly
        if(null !== $this->someJson){
            throw new Exception("The JSON can not be reset");
        }
        $this->someJson = json_decode($someJson);
    }
}
```
If we get the following data from a query
```js
{"id":12, "someValue":"foo", "someJson":{"key":"some value"}}
```
When this is populated to the model, the following will happen.
* FooModel object is created
* id will be set using `FooModel::setId($row->id) `
* someValue will be set using `$modelInstance->someValue = $row->someValue`
* someJson will be set using `FooModel::setSomeJson($row->someJson) `
