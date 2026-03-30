
# Citi Bank Investment Holdings

*This model accepts additional fields of type Object.*

## Structure

`CitiBankInvestmentHoldings`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AssetClasses` | [`List<AssetClassCitiBankInvestmentHoldings>`](../../doc/models/asset-class-citi-bank-investment-holdings.md) | Optional | - | List<AssetClassCitiBankInvestmentHoldings> getAssetClasses() | setAssetClasses(List<AssetClassCitiBankInvestmentHoldings> assetClasses) |
| `ChangeInPrice` | `Double` | Optional | - | Double getChangeInPrice() | setChangeInPrice(Double changeInPrice) |
| `Currency` | [`CurrencyCitiBankInvestmentHoldings`](../../doc/models/currency-citi-bank-investment-holdings.md) | Optional | - | CurrencyCitiBankInvestmentHoldings getCurrency() | setCurrency(CurrencyCitiBankInvestmentHoldings currency) |
| `CurrentUnitPrice` | `Double` | Optional | - | Double getCurrentUnitPrice() | setCurrentUnitPrice(Double currentUnitPrice) |
| `CurrentUnitPriceDate` | `LocalDateTime` | Optional | - | LocalDateTime getCurrentUnitPriceDate() | setCurrentUnitPriceDate(LocalDateTime currentUnitPriceDate) |
| `HoldingName` | `String` | Optional | - | String getHoldingName() | setHoldingName(String holdingName) |
| `HoldingType` | `String` | Optional | - | String getHoldingType() | setHoldingType(String holdingType) |
| `MarketValue` | `Double` | Optional | - | Double getMarketValue() | setMarketValue(Double marketValue) |
| `SecurityId` | `String` | Optional | - | String getSecurityId() | setSecurityId(String securityId) |
| `Symbol` | `String` | Optional | - | String getSymbol() | setSymbol(String symbol) |
| `Units` | `Double` | Optional | - | Double getUnits() | setUnits(Double units) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "assetClasses": [
    {
      "assetClass": "assetClass2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "changeInPrice": 43.26,
  "currency": {
    "currencyCode": "currencyCode0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "currentUnitPrice": 154.86,
  "currentUnitPriceDate": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

