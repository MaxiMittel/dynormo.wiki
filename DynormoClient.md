## `findOne`

### Description

The `findOne` function retrieves a single item from a table based on the provided partition and optional sort key. It returns a Promise that resolves to either the found item or `null` if no item is found. The datatype returned on success is the base type of the specified entity.

### Parameters

The `findOne` function can take up to two parameters: `partitionKey` and `sortKey`. It can be called with either the partitionKey, the sortKey, or a combination of both. If no sortKey is specified in your entity, the `findOne` function will only have the partitionKey as a parameter. If a static value is defined for either of the key attributes, that parameter can be omitted in the `findOne` function. The names of the key attributes are defined in the entity definition.

#### Function Signature

```typescript
findOne(partitionKey: string, sortKey: string): Promise<_Entity_Entity | null>
findOne(partitionKey: string): Promise<_Entity_Entity | null>
```

### Returns

The `findOne` function returns a Promise that resolves to either the found item or `null` if no item is found. The datatype returned on success is the base type of the specified entity.

### Example Usage

```typescript
const foundItem = await client.entity.findOne("pk", "sk");
if (foundItem) {
  // Item found
  console.log(foundItem);
} else {
  // Item not found
  console.log("Item not found");
}
```

## `findMany`

### Description

The `findMany` function retrieves a list of items from a table based on the provided filter expression and optional key condition. It returns a Promise that resolves to either the found items or an empty array if no items are found. The datatype of the item list returned on success is the base type of the specified entity.

### Parameters

The `findMany` function takes one paramter of type `_Entity_FindManyInput`. The `_Entity_FindManyInput` type is defined as follows:

```typescript
type _Entity_FilterExpression = {
  OR?: _Entity_FilterExpression[];
  AND?: _Entity_FilterExpression[];
  NOT?: _Entity_FilterExpression[];

  // Other attributes defined in the entity e.g.
  stringAttr?: FilterExpression<string> | string;
  numberAttr?: FilterExpression<number> | number;
  dateAttr?: FilterExpression<Date> | Date;
};

type _Entity_KeyCondition = {
  OR?: _Entity_KeyCondition[];
  AND?: _Entity_KeyCondition[];
  NOT?: _Entity_KeyCondition[];

  // Key attributes defined in the entity e.g.
  partitionKey?: FilterExpression<string> | string;
  sortKey?: FilterExpression<string> | string;
};

type _Entity_FindManyInput = {
  where?: _Entity_FilterExpression;
  key?: _Entity_KeyCondition;
  limit?: number;
  startKey?: any;
};
```

The `where` attribute is used to define the filter expression for the query. The `key` attribute is used to define the key condition for the query. The `limit` attribute is used to define the maximum number of items to return. The `startKey` attribute is used to define the start key for the query. The `startKey` attribute is only used when paginating results.
When no `key` attribute is provided, the `findMany` function will use a `SCAN` operation to retrieve the items. When a `key` attribute is provided, the `findMany` function will use a `QUERY` operation to retrieve the items.

#### Function Signature

```typescript
findMany(query: _Entity_FindManyInput): Promise<_Entity_FindManyOutput>;
```

### Returns

The `findMany` function returns a Promise that resolves to a `_Entity_FindManyOutput` object. The `_Entity_FindManyOutput` object is defined as follows:

```typescript
type _Entity_FindManyOutput = {
  items: _Entity_Entity[];
  count: number;
  lastKey?: any;
};
```

The `items` attribute is an array of items that match the query. The `count` attribute is the number of items that match the query. The `lastKey` attribute is the last key of the query. The `lastKey` attribute is only returned when paginating results.

### Example Usage

```typescript
const items = await client.entity.findMany({
  where: {
    stringAttr: "someValue",
    numberAttr: {
      gt: 10,
    },
  },
  key: {
    partitionKey: {
      beginsWith: "somePrefix",
    },
  },
});
```

## `findFirst`

### Description

The `findFirst` function retrieves a single item from a table based on the provided filter expression and optional key condition. It returns a Promise that resolves to either the found item or `null` if no item is found. The datatype returned on success is the base type (`_Entity_Entity`) of the specified entity.

### Parameters

The `findFirst` function takes the same paramter as the `findMany`function but without the `limit` and `startKey` attributes. The `_Entity_FindFirstInput` type is defined as follows:

```typescript
type _Entity_FindFirstInput = {
  where?: _Entity_FilterExpression;
  key?: _Entity_KeyCondition;
};
```

The `where` attribute is used to define the filter expression for the query. The `key` attribute is used to define the key condition for the query. When no `key` attribute is provided, the `findFirst` function will use a `SCAN` operation to retrieve the items. When a `key` attribute is provided, the `findFirst` function will use a `QUERY` operation to retrieve the items.

#### Function Signature

```typescript
findFirst(query: _Entity_FindFirstInput): Promise<_Entity_Entity | null>;
```

### Returns

The `findFirst` function returns a Promise that resolves to a `_Entity_Entity` object or `null` if no item is found.

### Example Usage

```typescript
const item = await client.entity.findFirst({
  where: {
    stringAttr: "someValue",
    numberAttr: {
      gt: 10,
    },
  },
  key: {
    partitionKey: {
      beginsWith: "somePrefix",
    },
  },
});
```
