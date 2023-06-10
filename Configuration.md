When setting up a new project, you will need to create a configuration file. The configuration file is a JSON file that contains the following properties:

- `entities`: An array of entity definitions

The default name for the configuration file is `dynormo.config.json`. You can specify a different name for the configuration file using the `--config` option.

## Example

```json
{
  "entities": ["entities/User.json"]
}
```
