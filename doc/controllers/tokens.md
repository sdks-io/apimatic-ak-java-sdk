# Tokens

Token Management

```java
TokensController tokensController = client.getTokensController();
```

## Class Name

`TokensController`

## Methods

* [Get-Token](../../doc/controllers/tokens.md#get-token)
* [Revoke-Token](../../doc/controllers/tokens.md#revoke-token)


# Get-Token

The token endpoint is used to **obtain** tokens during authorization or to **refresh** tokens without having to go through authorization again. In each successful token response, you will receive a new `id_token` and a new `refresh_token`.

> ⚠️ Please note!
> 
> Use the correct schema (detailed below) for the type of token request you're making. The initial token request and the refresh token requests require different security schemas and parameters.

## Obtain tokens

To obtain the initial set of tokens or to reauthorize, you will need the following:

- `grant_type` must be set to `authorization_code`.
- `redirect_uri` must be the same as your app's registered `redirect_uri`.
- `code` is the authorization code from the end-user's authentication flow. See: [Get authorization code](https://docs.akoya.com/reference/get-authorization-code).
- **Security**: Include Basic Auth in the header of the call. Select "Basic Auth" in Try it and use your `client_id` and `client_secret` as username & password.

## Refresh tokens

Refresh token expiration times are set by the provider.

- `grant_type` must be set to `refresh_token`.
- `refresh_token` must be set to the refresh token received in the most recent, previous obtain or refresh token call for your end-user.
- **Security**: Include your `client_id` and `client_secret` **in the body of the request**. Remove any information from "Basic Auth" (username and password) in Try it.

## Responses

Token requests return a new set of tokens. If refreshing or reauthorizing tokens, they will replace the tokens from your previous, successful obtain or refresh token call.

The `id_token` (JWT) is a short-lived token. It's used as the **bearer token** for data calls. To ensure data calls are secure, the `id_token` must be renewed regularly. To retrieve a new `id_token`, use the refresh token request. [Read more about tokens](https://docs.akoya.com/docs/token-flow).

```java
CompletableFuture<ApiResponse<TokenExampleResponse>> getTokenAsync(
    final String grantType,
    final String redirectUri,
    final String code)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `grantType` | `String` | Form, Required | Set to `authorization_code` to indicate an authorization code will be returned |
| `redirectUri` | `String` | Form, Required | URI where user will be redirected after end-users authorization is complete. It must be the same as the URI called in the authorization request |
| `code` | `String` | Form, Required | Authorization code from end-user's authentication. |

## Server

`Server.DEFAULT1`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TokenExampleResponse`](../../doc/models/token-example-response.md).

## Example Usage

```java
String grantType = "authorization_code";
String redirectUri = "redirect_uri8";
String code = "code8";

tokensController.getTokenAsync(grantType, redirectUri, code).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ErrorResponseException) {
        ErrorResponseException errorResponseException = (ErrorResponseException) cause;
        errorResponseException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Revoke-Token

This request revokes tokens granted on behalf of the end-user.

- **Security**: Include your `client_id` and `client_secret` **in the body of the request**. Remove any information from "Basic Auth" (username and password) in Try it.

:information_source: **Note** This endpoint does not require authentication.

```java
CompletableFuture<ApiResponse<Void>> revokeTokenAsync(
    final String clientId,
    final String clientSecret,
    final String token,
    final String tokenTypeHint,
    final String akoyaId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientId` | `String` | Form, Required | Client ID |
| `clientSecret` | `String` | Form, Required | Client secret |
| `token` | `String` | Form, Required | Refresh token |
| `tokenTypeHint` | `String` | Form, Required | Accepts `refresh_token` |
| `akoyaId` | `String` | Header, Optional | Deprecated. Do not use. Trace ID for troubleshooting. Required until deprecated October 1, 2021. Akoya will automatically generate an ID and return it in the response header `x-akoya-interaction-id` |

## Server

`Server.DEFAULT1`

## Response Type

`void`

## Example Usage

```java
String clientId = "Client ID";
String clientSecret = "CLIENT_SECRET";
String token = "REFRESH_TOKEN";
String tokenTypeHint = "refresh_token";

tokensController.revokeTokenAsync(clientId, clientSecret, token, tokenTypeHint, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

