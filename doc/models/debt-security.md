
# Debt Security

*This model accepts additional fields of type Object.*

## Structure

`DebtSecurity`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CallDate` | `LocalDateTime` | Optional | - | LocalDateTime getCallDate() | setCallDate(LocalDateTime callDate) |
| `CallPrice` | `Double` | Optional | - | Double getCallPrice() | setCallPrice(Double callPrice) |
| `CouponMatureFrequency` | `String` | Optional | - | String getCouponMatureFrequency() | setCouponMatureFrequency(String couponMatureFrequency) |
| `CouponRate` | `Double` | Optional | - | Double getCouponRate() | setCouponRate(Double couponRate) |
| `ParValue` | `Double` | Optional | - | Double getParValue() | setParValue(Double parValue) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "callDate": "2016-03-13T12:52:32.123Z",
  "callPrice": 70.3,
  "couponMatureFrequency": "couponMatureFrequency4",
  "couponRate": 39.78,
  "parValue": 207.38,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

