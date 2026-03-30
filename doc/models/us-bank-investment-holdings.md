
# Us Bank Investment Holdings

*This model accepts additional fields of type Object.*

## Structure

`UsBankInvestmentHoldings`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AssetClasses` | [`List<AssetClass>`](../../doc/models/asset-class.md) | Optional | - | List<AssetClass> getAssetClasses() | setAssetClasses(List<AssetClass> assetClasses) |
| `AverageCost` | `Boolean` | Optional | - | Boolean getAverageCost() | setAverageCost(Boolean averageCost) |
| `ChangeInPrice` | `Double` | Optional | - | Double getChangeInPrice() | setChangeInPrice(Double changeInPrice) |
| `Currency` | [`Currency`](../../doc/models/currency.md) | Optional | - | Currency getCurrency() | setCurrency(Currency currency) |
| `CurrentUnitPrice` | `Double` | Optional | - | Double getCurrentUnitPrice() | setCurrentUnitPrice(Double currentUnitPrice) |
| `CurrentUnitPriceDate` | `LocalDateTime` | Optional | - | LocalDateTime getCurrentUnitPriceDate() | setCurrentUnitPriceDate(LocalDateTime currentUnitPriceDate) |
| `DebtSecurity` | [`DebtSecurity`](../../doc/models/debt-security.md) | Optional | - | DebtSecurity getDebtSecurity() | setDebtSecurity(DebtSecurity debtSecurity) |
| `Description` | `String` | Optional | - | String getDescription() | setDescription(String description) |
| `FiAssetClasses` | [`List<FiAssetClass>`](../../doc/models/fi-asset-class.md) | Optional | - | List<FiAssetClass> getFiAssetClasses() | setFiAssetClasses(List<FiAssetClass> fiAssetClasses) |
| `FiAttributes` | [`List<FiAttribute>`](../../doc/models/fi-attribute.md) | Optional | - | List<FiAttribute> getFiAttributes() | setFiAttributes(List<FiAttribute> fiAttributes) |
| `HoldingId` | `String` | Optional | - | String getHoldingId() | setHoldingId(String holdingId) |
| `HoldingName` | `String` | Optional | - | String getHoldingName() | setHoldingName(String holdingName) |
| `HoldingType` | `String` | Optional | - | String getHoldingType() | setHoldingType(String holdingType) |
| `MarketValue` | `Double` | Optional | - | Double getMarketValue() | setMarketValue(Double marketValue) |
| `MutualFundSecurity` | [`MutualFundSecurity`](../../doc/models/mutual-fund-security.md) | Optional | - | MutualFundSecurity getMutualFundSecurity() | setMutualFundSecurity(MutualFundSecurity mutualFundSecurity) |
| `OptionSecurity` | [`OptionSecurity`](../../doc/models/option-security.md) | Optional | - | OptionSecurity getOptionSecurity() | setOptionSecurity(OptionSecurity optionSecurity) |
| `OriginalPurchaseDate` | `LocalDateTime` | Optional | - | LocalDateTime getOriginalPurchaseDate() | setOriginalPurchaseDate(LocalDateTime originalPurchaseDate) |
| `OtherSecurity` | `Object` | Optional | - | Object getOtherSecurity() | setOtherSecurity(Object otherSecurity) |
| `PurchasedPrice` | `Double` | Optional | - | Double getPurchasedPrice() | setPurchasedPrice(Double purchasedPrice) |
| `SecurityId` | `String` | Optional | - | String getSecurityId() | setSecurityId(String securityId) |
| `SecurityIdType` | `String` | Optional | - | String getSecurityIdType() | setSecurityIdType(String securityIdType) |
| `StockSecurity` | `Object` | Optional | - | Object getStockSecurity() | setStockSecurity(Object stockSecurity) |
| `SweepSecurity` | `Object` | Optional | - | Object getSweepSecurity() | setSweepSecurity(Object sweepSecurity) |
| `Symbol` | `String` | Optional | - | String getSymbol() | setSymbol(String symbol) |
| `TaxLots` | [`List<TaxLot>`](../../doc/models/tax-lot.md) | Optional | - | List<TaxLot> getTaxLots() | setTaxLots(List<TaxLot> taxLots) |
| `Units` | `Double` | Optional | - | Double getUnits() | setUnits(Double units) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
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
  "changeInPrice": 152.88,
  "currency": {
    "currencyCode": "currencyCode0",
    "currencyRate": 27.48,
    "originalCurrencyCode": "originalCurrencyCode4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "currentUnitPrice": 210.76,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

