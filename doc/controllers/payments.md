# Payments

Payments

```java
PaymentsController paymentsController = client.getPaymentsController();
```

## Class Name

`PaymentsController`


# Payment-Networks

This product supports use cases such as payment enablement or account opening. The response includes identifiers necessary to make ACH and RTP payments. Identifiers include account number, routing number, identifier type (actual or tokenized account number), and payment network type such as ACH or RTP.

<br>
To see the response schema, select the `200` response below. For an example payload response, see the `200` example response below the *Try it* feature.

> 🛑
> 
> The *id_token* should be used as the bearer token with this call.

```java
CompletableFuture<ApiResponse<ArrayOfAccountPaymentNetworks>> paymentNetworksAsync(
    final String version,
    final String providerId,
    final String accountId,
    final XAkoyaInteractionType xAkoyaInteractionType)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `String` | Template, Required | Akoya major version number. Do not use minor version numbers. For instance, use v2 and not v2.2 |
| `providerId` | `String` | Template, Required | Id of provider |
| `accountId` | `String` | Template, Required | Account Identifier |
| `xAkoyaInteractionType` | [`XAkoyaInteractionType`](../../doc/models/x-akoya-interaction-type.md) | Header, Optional | Optional but recommended header to include with each data request.<br>Allowed values are `user` or `batch`.<br>`user` indicates a request is prompted by an end-user action.<br>`batch` indicates the request is part of a batch process. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ArrayOfAccountPaymentNetworks`](../../doc/models/array-of-account-payment-networks.md).

## Example Usage

```java
String version = "v2";
String providerId = "mikomo";
String accountId = ":accountId";
XAkoyaInteractionType xAkoyaInteractionType = XAkoyaInteractionType.BATCH;

paymentsController.paymentNetworksAsync(version, providerId, accountId, xAkoyaInteractionType).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ErrorEntityException) {
        ErrorEntityException errorEntityException = (ErrorEntityException) cause;
        errorEntityException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "paymentNetworks": [
    {
      "bankId": "125000024",
      "identifier": "454992210071",
      "identifierType": "ACCOUNT_NUMBER",
      "type": "US_ACH",
      "transferIn": true,
      "transferOut": true
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | 602 - Customer does not have authorization to perform this action. The customer may have revoked access through provider and would need to reauthenticate. | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 403 | 403 - The `providerId` is wrong or your app doesn't have a subscription to the provider. | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 404 | 701 - Account not found. The `accountId` may be wrong. | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |

