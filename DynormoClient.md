### Description

The `DynormoClient` class is the main class of the Dynormo library. It is used to create a client object that can be used to interact with DynamoDB tables and the defined entities. How to create entities is described in the [Entity](#entity) section.

### Initialization

```typescript
const client = new DynormoClient({
  client: new DynamoDBClient({
    region: "eu-central-1",
  }),
});
```

The `DynormoClient` class takes one parameter of type `DynormoClientOptions`. The `DynormoClientOptions` type is defined as follows:

```typescript
export type DynormoClientOptions = {
  endpoint?: string;
  region?: string;
  credentials?: {
    accessKeyId: string;
    secretAccessKey: string;
    sessionToken?: string;
  };
  client?: DynamoDBClient;
  tables?: {
    [key: string]: string;
  },
  validators?: {
    [key: string]?: ValidationConfig<T, U>;
  };
};
```

You can pass your own `DynamoDBClient` instance to the `DynormoClient` constructor. If you do not pass a `DynamoDBClient` instance, the `DynormoClient` will create one for you using the provided options.

The tables option is an object that maps the name of the table to the name of the entity. This is useful when you want to use a different name for the table than specified in the entity definition or when you want to use different tables for different environments.

The validators option is an object that adds custom validation functions to the entity. The key of the object is the name of the entity. For more information see the [Validation](/validation) section.

### Usage

Once the `generate` command was executed the `DynormoClient` class can be imported from the generated `dynormo` module.

```typescript
import { DynormoClient } from ".dynormo";
```

Once an instance of the `DynormoClient` class is created, you can use it to interact with DynamoDB tables and the defined entities.

```typescript
const client = new DynormoClient({
  client: new DynamoDBClient({
    region: "eu-central-1",
  }),
});
```

**NOTE**: It is recommended to create a single instance of the `DynormoClient` class and reuse it throughout your application.

The entites will be available on the `client` object. The name of the entity is the name of the entity specified in your entity defintion in **lowercase**.

```typescript
const item = await client.yourentityname.findOne("pk", "sk");
```

## `create`

### Description

The `create` function creates a new item in a table. It returns a Promise that resolves to the created item. The datatype returned on success is the base type (`_Entity_Entity`) of the specified entity.

### Parameters

The `create` function takes one paramter of type `Create_Entity_Input`. The `Create_Entity_Input` type is defined as follows:

```typescript
type Create_Entity_Input = {
  // Key attributes defined in the entity e.g.
  partitionKey?: string;
  sortKey: string;
  stringAttr: string;
  numberAttr: number;
  dateAttr: Date;
};
```

All attributes defined in the entity are required when creating a new item. Attributes marked as nullable, have a default value or have a generator assigned to them are optional. When a nullable attribute is not provided, it will be set to `null` in the created item. When an attribute with a default value is not provided, it will be set to the default value in the created item. When an attribute with a generator is not provided, it will be set to the generated value in the created item.

#### Function Signature

```typescript
create(item: Create_Entity_Input): Promise<_Entity_Entity>;
```

### Returns

The `create` function returns a Promise that resolves to the created `_Entity_Entity` object.

### Example Usage

```typescript
const item = await client.entity.create({
  partitionKey: "somePartitionKey",
  sortKey: "someSortKey",
  stringAttr: "someValue",
  numberAttr: 10,
  dateAttr: new Date(),
});
```

---

## `update`

### Description

The `update` function updates an item in a table, given the key attributes of the item and the attributes to update.

### Parameters

The parameters of the `update` function vary depending on your entity defintion. The first parameter is always the partitionKey. If your entity has a sortKey, the second parameter is the sortKey. The third parameter is an object containing the attributes to update. The names of the key attributes are defined in the entity definition.

#### Function Signature

```typescript
update(partitionKey: string, sortKey: string, item: Update_Entity_Input): Promise<_Entity_Entity>;
```

### Returns

The `update` function returns a Promise that resolves to the updated `_Entity_Entity` object.

### Example Usage

```typescript
await client.entity.update("somePartitionKey", "someSortKey", {
  stringAttr: "someValue",
  numberAttr: 10,
  dateAttr: new Date(),
});
```

---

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
  index?: string;
  limit?: number;
  startKey?: any;
};
```

The `where` attribute is used to define the filter expression for the query. The `key` attribute is used to define the key condition for the query. The `limit` attribute is used to define the maximum number of items to return. The `startKey` attribute is used to define the start key for the query. The `startKey` attribute is only used when paginating results.
When no `key` attribute is provided, the `findMany` function will use a `SCAN` operation to retrieve the items. When a `key` attribute is provided, the `findMany` function will use a `QUERY` operation to retrieve the items. The `index` attribute is used to define the index to use for the `QUERY` operation. The `index` attribute is only used when a `key` attribute is provided.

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

## `findAll`

### Description

**NOTE:** For large tables, the `findAll` function can be very expensive. It is recommended to use the `findMany` function instead.

The `findAll` function retrieves a list of all items from a table matching the provided filter expression and optional key condition. It returns a Promise that resolves to either the found items or an empty array if no items are found. The datatype of the item list returned on success is the base type of the specified entity.

### Parameters

The `findAll` function takes one paramter of type `_Entity_FindAllInput`. The `_Entity_FindAllInput` type is defined as follows:

```typescript
type _Entity_FindAllInput = {
  where?: _Entity_FilterExpression;
  key?: _Entity_KeyCondition;
  limit?: number;
};
```

The `where` attribute is used to define the filter expression for the query. The `key` attribute is used to define the key condition for the query. The `limit` attribute is used to define the maximum number of items to return, it is recommended to not set this. The `startKey` attribute is used to define the start key for the query. The `startKey` attribute is only used when paginating results. When no `key` attribute is provided, the `findAll` function will use a `SCAN` operation to retrieve the items. When a `key` attribute is provided, the `findAll` function will use a `QUERY` operation to retrieve the items.

#### Function Signature

```typescript
findAll(query: _Entity_FindAllInput): Promise<_Entity_Entity[]>;
```

### Returns

The `findAll` function returns a Promise that resolves to an array of items that match the query.

### Example Usage

```typescript
const items = await client.entity.findAll({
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
  limit?: number;
};
```

The `where` attribute is used to define the filter expression for the query. The `key` attribute is used to define the key condition for the query. When no `key` attribute is provided, the `findFirst` function will use a `SCAN` operation to retrieve the items. When a `key` attribute is provided, the `findFirst` function will use a `QUERY` operation to retrieve the items.
The `limit` attribute is used to define the maximum number of items that will be searched.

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

---

## `delete`

### Description

The `delete` function deletes an item from a table, given the key attributes of the item.

### Parameters

The `delete` function can take up to two parameters: `partitionKey` and `sortKey`. It can be called with either the partitionKey, the sortKey, or a combination of both. If no sortKey is specified in your entity, the `delete` function will only have the partitionKey as a parameter. If a static value is defined for either of the key attributes, that parameter can be omitted in the `delete` function. The names of the key attributes are defined in the entity definition.

#### Function Signature

```typescript
delete(partitionKey: string, sortKey: string): Promise<void>;
delete(partitionKey: string): Promise<void>;
```

### Returns

The `delete` function returns a Promise that resolves if the item was deleted successfully.

### Example Usage

```typescript
await client.entity.delete("somePartitionKey", "someSortKey");
```

## `deleteMany`

### Description

The `deleteMany` function deletes multiple items from a table based on the provided filter expression and optional key condition.

### Parameters

The `deleteMany` function takes the same paramter as the `findMany` function, which you can read about [here](#findmany).

#### Function Signature

```typescript
deleteMany(query: _Entity_FindManyInput): Promise<void>;
```

### Returns

The `deleteMany` function returns a Promise that resolves if the item was deleted successfully.

### Example Usage

```typescript
await client.entity.deleteMany({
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
