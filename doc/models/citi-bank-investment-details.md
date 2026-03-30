
# Citi Bank Investment Details

*This model accepts additional fields of type Object.*

## Structure

`CitiBankInvestmentDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Holdings` | [`CitiBankInvestmentHoldings`](../../doc/models/citi-bank-investment-holdings.md) | Optional | - | CitiBankInvestmentHoldings getHoldings() | setHoldings(CitiBankInvestmentHoldings holdings) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "holdings": {
    "assetClasses": [
      {
        "assetClass": "assetClass2",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "assetClass": "assetClass2",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "changeInPrice": 194.28,
    "currency": {
      "currencyCode": "currencyCode0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "currentUnitPrice": 252.16,
    "currentUnitPriceDate": "2016-03-13T12:52:32.123Z",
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

