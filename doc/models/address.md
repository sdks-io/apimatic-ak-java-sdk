
# Address

Postal address

*This model accepts additional fields of type Object.*

## Structure

`Address`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Line1` | `String` | Optional | Address line 1. May contain full address if not separated | String getLine1() | setLine1(String line1) |
| `Line2` | `String` | Optional | Address line 2 | String getLine2() | setLine2(String line2) |
| `Line3` | `String` | Optional | Address line 3 | String getLine3() | setLine3(String line3) |
| `City` | `String` | Optional | City | String getCity() | setCity(String city) |
| `State` | `String` | Optional | State or province. Deprecated, will remove in FDX V6.0 | String getState() | setState(String state) |
| `Region` | `String` | Optional | State or province or territory. Replaces "state" property | String getRegion() | setRegion(String region) |
| `PostalCode` | `String` | Optional | Postal code | String getPostalCode() | setPostalCode(String postalCode) |
| `Country` | `String` | Optional | ISO 3166 Country Code | String getCountry() | setCountry(String country) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "line1": "line10",
  "line2": "line22",
  "line3": "line30",
  "city": "city8",
  "state": "state4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

