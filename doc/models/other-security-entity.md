
# Other Security Entity

Information about the security specific to the type of security

*This model accepts additional fields of type Object.*

## Structure

`OtherSecurityEntity`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TypeDescription` | `String` | Optional | Description of Other Security | String getTypeDescription() | setTypeDescription(String typeDescription) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "typeDescription": "typeDescription6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

