
# Currency Citi Bank Investment Holdings

*This model accepts additional fields of type Object.*

## Structure

`CurrencyCitiBankInvestmentHoldings`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrencyCode` | `String` | Optional | ISO 4217 currency code | String getCurrencyCode() | setCurrencyCode(String currencyCode) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "currencyCode": "currencyCode2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

