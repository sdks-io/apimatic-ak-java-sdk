
# Currency

*This model accepts additional fields of type Object.*

## Structure

`Currency`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrencyCode` | `String` | Optional | ISO 4217 currency code | String getCurrencyCode() | setCurrencyCode(String currencyCode) |
| `CurrencyRate` | `Double` | Optional | - | Double getCurrencyRate() | setCurrencyRate(Double currencyRate) |
| `OriginalCurrencyCode` | `String` | Optional | ISO 4217 currency code | String getOriginalCurrencyCode() | setOriginalCurrencyCode(String originalCurrencyCode) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "currencyCode": "currencyCode8",
  "currencyRate": 189.2,
  "originalCurrencyCode": "originalCurrencyCode4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

