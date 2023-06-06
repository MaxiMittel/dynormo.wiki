## `findOne`

### Description

The `findOne` function retrieves a single item from a table based on the provided partition and optional sort key. It returns a Promise that resolves to either the found item or `null` if no item is found. The datatype returned on success is the base type of the specified entity.

### Parameters

The `findOne` function can take up to two parameters: `partitionKey` and `sortKey`. It can be called with either the partitionKey, the sortKey, or a combination of both. If no sortKey is specified in your entity, the `findOne` function will only have the partitionKey as a parameter. If a static value is defined for either of the key attributes, that parameter can be omitted in the `findOne` function. The names of the key attributes are defined in the entity definition.

#### Function Signature

```typescript
findOne(partitionKey: string, sortKey: string): Promise<T | null>
findOne(partitionKey: string): Promise<T | null>
```

### Returns

The `findOne` function returns a Promise that resolves to either the found item or `null` if no item is found. The datatype returned on success is the base type of the specified entity.

### Example Usage

```javascript
const foundItem = await client.entity.findOne("pk", "sk");
if (foundItem) {
  // Item found
  console.log(foundItem);
} else {
  // Item not found
  console.log("Item not found");
}
```
