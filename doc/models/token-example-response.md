
# Token Example Response

*This model accepts additional fields of type Object.*

## Structure

`TokenExampleResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TokenType` | `String` | Required | - | String getTokenType() | setTokenType(String tokenType) |
| `ExpiresIn` | `int` | Required | - | int getExpiresIn() | setExpiresIn(int expiresIn) |
| `RefreshToken` | `String` | Required | - | String getRefreshToken() | setRefreshToken(String refreshToken) |
| `IdToken` | `String` | Required | - | String getIdToken() | setIdToken(String idToken) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "token_type": "bearer",
  "expires_in": 86399,
  "refresh_token": "ChlnNm5hdWV4ZWN0aWdpdmJvdn...ZXZwbXNpaXh5ZWN6dWE3a21kbjZt",
  "id_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjJ...lAQGaJAsWlA3YdBBaL2ftE-v2g4fctKOug",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

