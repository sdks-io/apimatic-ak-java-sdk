
# Us Bank Investment Details

*This model accepts additional fields of type Object.*

## Structure

`UsBankInvestmentDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Holdings` | [`UsBankInvestmentHoldings`](../../doc/models/us-bank-investment-holdings.md) | Optional | - | UsBankInvestmentHoldings getHoldings() | setHoldings(UsBankInvestmentHoldings holdings) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "holdings": {
    "assetClasses": [
      {
        "assetClass": "assetClass2",
        "percent": 174.1,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "assetClass": "assetClass2",
        "percent": 174.1,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "averageCost": false,
    "changeInPrice": 194.28,
    "currency": {
      "currencyCode": "currencyCode0",
      "currencyRate": 27.48,
      "originalCurrencyCode": "originalCurrencyCode4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "currentUnitPrice": 252.16,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

