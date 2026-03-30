
# Refresh Tokens

Once the ID Token expires, you will need to call the token endpoint to obtain a new set of tokens. The refresh token expiration is set by the data provider.

*This model accepts additional fields of type Object.*

## Structure

`RefreshTokens`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `GrantType` | `String` | Required | Set to `refresh_token` to indicate a new id token will be returned<br><br>**Default**: `"refresh_token"` | String getGrantType() | setGrantType(String grantType) |
| `RefreshToken` | `String` | Required | The refresh token | String getRefreshToken() | setRefreshToken(String refreshToken) |
| `ClientId` | `String` | Required | Your app's client ID from Akoya | String getClientId() | setClientId(String clientId) |
| `ClientSecret` | `String` | Required | Your app's Client secret | String getClientSecret() | setClientSecret(String clientSecret) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "grant_type": "refresh_token",
  "refresh_token": "refresh_token6",
  "client_id": "client_id8",
  "client_secret": "client_secret4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

