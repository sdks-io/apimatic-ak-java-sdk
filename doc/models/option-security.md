
# Option Security

*This model accepts additional fields of type Object.*

## Structure

`OptionSecurity`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ExpireDate` | `LocalDateTime` | Optional | - | LocalDateTime getExpireDate() | setExpireDate(LocalDateTime expireDate) |
| `OptionType` | `String` | Optional | - | String getOptionType() | setOptionType(String optionType) |
| `Secured` | `String` | Optional | - | String getSecured() | setSecured(String secured) |
| `StrikePrice` | `Double` | Optional | - | Double getStrikePrice() | setStrikePrice(Double strikePrice) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "expireDate": "2016-03-13T12:52:32.123Z",
  "optionType": "optionType6",
  "secured": "secured2",
  "strikePrice": 147.3,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

