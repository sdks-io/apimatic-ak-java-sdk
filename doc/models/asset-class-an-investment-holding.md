
# Asset Class an Investment Holding

*This model accepts additional fields of type Object.*

## Structure

`AssetClassAnInvestmentHolding`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AssetClass` | [`AssetClassAssetClass`](../../doc/models/asset-class-asset-class.md) | Optional | - | AssetClassAssetClass getAssetClass() | setAssetClass(AssetClassAssetClass assetClass) |
| `Percent` | `Double` | Optional | Percentage of asset class that falls under this asset | Double getPercent() | setPercent(Double percent) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "assetClass": "SMALLSTOCK",
  "percent": 58.34,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

