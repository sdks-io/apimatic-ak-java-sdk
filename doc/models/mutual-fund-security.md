
# Mutual Fund Security

*This model accepts additional fields of type Object.*

## Structure

`MutualFundSecurity`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ReinvestCapitalGains` | `Boolean` | Optional | - | Boolean getReinvestCapitalGains() | setReinvestCapitalGains(Boolean reinvestCapitalGains) |
| `ReinvestDividends` | `Boolean` | Optional | - | Boolean getReinvestDividends() | setReinvestDividends(Boolean reinvestDividends) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "reinvestCapitalGains": false,
  "reinvestDividends": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

