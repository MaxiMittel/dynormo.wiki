### Subscribing to a Query

Dynormo allows you to subscribe to a query and react to changes in the data. The subscription will be triggered whenever the data changes in a way that affects the query result.

#### Syntax

```typescript
client.<tableName>.subscribe(eventType: string, callback: (item: T) => void): void
```

#### Parameters

| Parameter   | Type                | Description                                                                                                   |
| ----------- | ------------------- | ------------------------------------------------------------------------------------------------------------- |
| `eventType` | `ItemEvent`         | The type of event to subscribe to. Can be `CREATE`, `UPDATE` or `DELETE`.                                     |
| `callback`  | `(item: T) => void` | A function that will be called when the event occurs. The function receives the affected item as a parameter. |

#### Example

```typescript
// Subscribe to 'CREATE' events
client.users.subscribe("CREATE", (item) => {
  console.log(item);
});

// Subscribe to 'UPDATE' events
client.users.subscribe("UPDATE", (item) => {
  console.log(item);
});

// Subscribe to 'DELETE' events
client.users.subscribe("DELETE", (item) => {
  console.log(item);
});
```

In the above example, the `console.log` function will be called whenever an item is created or updated in the `users` table. The created or updated item will be passed to the function as a parameter.

Note: The `subscribe` will be triggered **after** the data has been modified in the database.
