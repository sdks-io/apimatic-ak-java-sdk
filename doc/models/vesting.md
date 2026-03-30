
# Vesting

*This model accepts additional fields of type Object.*

## Structure

`Vesting`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `VestedQuantity` | `Double` | Optional | Vested quantity (Vested shares total qty of vesting tranche) | Double getVestedQuantity() | setVestedQuantity(Double vestedQuantity) |
| `VestedValue` | `Double` | Optional | Vested balance at grant (aggregate of all vestings) | Double getVestedValue() | setVestedValue(Double vestedValue) |
| `VestingDate` | `LocalDateTime` | Optional | - | LocalDateTime getVestingDate() | setVestingDate(LocalDateTime vestingDate) |
| `VestExpireDate` | `LocalDateTime` | Optional | - | LocalDateTime getVestExpireDate() | setVestExpireDate(LocalDateTime vestExpireDate) |
| `VestedStatus` | `String` | Optional | - | String getVestedStatus() | setVestedStatus(String vestedStatus) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "vestedQuantity": 86.14,
  "vestedValue": 183.4,
  "vestingDate": "2016-03-13T12:52:32.123Z",
  "vestExpireDate": "2016-03-13T12:52:32.123Z",
  "vestedStatus": "vestedStatus6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

