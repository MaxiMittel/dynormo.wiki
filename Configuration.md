When setting up a new project, you will need to create a configuration file. The configuration file is a JSON file that contains the following properties:

| Property           | Options                | Default   | Description                                                                                                          |
| ------------------ | ---------------------- | --------- | -------------------------------------------------------------------------------------------------------------------- |
| `entities`         | Array of strings       | `[]`      | An array of entity definitions. Each entity definition is a path to a JSON file that contains the entity definition. |
| `options.generate` | `'types' \| 'classes'` | `'types'` | Specifies whether the generated types should be a TypeScript `type` or `class`. Defaults to `type`.                   |

The default name for the configuration file is `dynormo.config.json`. You can specify a different name for the configuration file using the `--config` option.

## Example

```json
{
  "entities": ["entities/User.json"],
  "options": {
    "generate": "types"
  }
}
```
