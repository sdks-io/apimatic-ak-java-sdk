
# Tax Lot

*This model accepts additional fields of type Object.*

## Structure

`TaxLot`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CostBasis` | `Double` | Optional | - | Double getCostBasis() | setCostBasis(Double costBasis) |
| `CurrentValue` | `Double` | Optional | - | Double getCurrentValue() | setCurrentValue(Double currentValue) |
| `OriginalPurchaseDate` | `LocalDateTime` | Optional | - | LocalDateTime getOriginalPurchaseDate() | setOriginalPurchaseDate(LocalDateTime originalPurchaseDate) |
| `PurchasedPrice` | `Double` | Optional | - | Double getPurchasedPrice() | setPurchasedPrice(Double purchasedPrice) |
| `Quantity` | `Double` | Optional | - | Double getQuantity() | setQuantity(Double quantity) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "costBasis": 225.68,
  "currentValue": 37.64,
  "originalPurchaseDate": "2016-03-13T12:52:32.123Z",
  "purchasedPrice": 14.46,
  "quantity": 48.54,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

