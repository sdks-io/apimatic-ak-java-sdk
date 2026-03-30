
# Error Entity Line of Credit Balances

Present if an error was encountered while retrieving this account

*This model accepts additional fields of type Object.*

## Structure

`ErrorEntityLineOfCreditBalances`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | `Integer` | Optional | Long term persistent identifier which can be used to trace error condition back to log information | Integer getCode() | setCode(Integer code) |
| `Message` | `String` | Optional | End user displayable information which might help the customer diagnose an error | String getMessage() | setMessage(String message) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "code": 82,
  "message": "message4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

