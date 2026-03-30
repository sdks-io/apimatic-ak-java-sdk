
# Error Entity Exception

An error entity which can be used at the API level for error responses or at the account level to indicate a problem specific to a particular account.

*This model accepts additional fields of type Object.*

## Structure

`ErrorEntityException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | `Integer` | Optional | Long term persistent identifier which can be used to trace error condition back to log information | Integer getCode() | setCode(Integer code) |
| `Message` | `String` | Optional | End user displayable information which might help the customer diagnose an error | String getMessageField() | setMessageField(String messageField) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "code": 50,
  "message": "message4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

