## `findOne`

### Description
This function retrieves a single item from a database table based on the provided partition key and optional sort key. It returns a Promise that resolves to either the found item or `null` if no item is found.

### Parameters
The function can take up to two parameters, it is either the partitionKey, the sortKey or a combination of both. If no sortKey is specified `findOne` will only have the partitionKey as a parameter. If for one of both key attributes a static value is defined this, the parameter will be omitted in the `findOne` function.

### Returns
A Promise that resolves to the found item or `null` if no item is found.

### Example Usage
```javascript
const foundItem = await client.entity.findOne("examplePartitionKey");
if (foundItem) {
    // Item found
    console.log(foundItem);
} else {
    // Item not found
    console.log("Item not found");
}
```