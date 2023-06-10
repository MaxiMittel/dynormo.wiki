Entity definitions are used to define the schema of a DynamoDB table. The schema is used to generate the necessary code to interact with the table. A DynamoDB table can have multiple entities defined for it. Each entity is defined in a separate JSON file.

## Entity Options

- `table`: Specifies the name of the DynamoDB table
- `name`: Specifies the name of the entity

## Generators

Dynormo supports the following generators:

- `UUID`: Generates a UUID v4
- `NOW`: Generates the current date and time in ISO 8601 format

## Attributes

Dynormo supports the following attribute types:

- `string`
- `number`
- `boolean`
- `date`
- `list`
- `map`
- `set`
- `list<string>`
- `list<number>`
- `list<boolean>`
- `list<date>`
- `list<map>`
- `set<string>`
- `set<number>`

## Attribute Options

- `partitionKey`: Marks the attribute as the partition key
- `sortKey`: Marks the attribute as the sort key
- `generator`: Specifies the generator to use for the attribute
- `default`: Specifies the default value for the attribute
- `staticValue`: Specifies a static value for the attribute
- `nullable`: Specifies that the attribute is nullable
- `properties`: Specifies the properties of the attribute (only applicable to `map` and `list<map>` attributes)

## Example

```json
{
  "name": "User",
  "table": "dynormo-users",
  "attributes": {
    "partitionKey": {
      "type": "string",
      "partitionKey": true,
      "generator": "UUID"
    },
    "sortKey": {
      "type": "string",
      "sortKey": true,
      "staticValue": "static_key"
    },
    "stringAttr1": {
      "type": "string",
      "default": "default_value"
    },
    "stringAttr2": {
      "type": "string"
    },
    "dateAttr": {
      "type": "date",
      "generator": "NOW"
    }
  }
}
```
