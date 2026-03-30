# Transactions

Transactions

```java
TransactionsController transactionsController = client.getTransactionsController();
```

## Class Name

`TransactionsController`


# Get-Transactions

The transactions API allows you to retrieve transaction history of consumer-permissioned accounts.

> 🛑
> 
> The *id_token* should be used as the bearer token with this call.

For more information on how to paginate transaction results, please see: [Pagination](https://docs.akoya.com/v2/docs/pagination)

Use the `mode` query param to receive FDX-aligned, standardized data values (Beta). For example:

`https://sandbox-products.ddp.akoya.com/transactions/v2/mikomo?mode=standard`

`mode` is available in both sandbox and production.

`mode` is supported by a subset of providers. Log into the [Data Recipient Hub](https://recipient.ddp.akoya.com/login) and click [here](https://recipient.ddp.akoya.com/support/article/kA0Uw00000015GzKAI) to view a list of all providers supporting the `mode` parameter.

```java
CompletableFuture<ApiResponse<TransactionsEntity>> getTransactionsAsync(
    final String version,
    final String providerId,
    final String accountId,
    final LocalDateTime startTime,
    final LocalDateTime endTime,
    final String offset,
    final Integer limit,
    final XAkoyaInteractionType xAkoyaInteractionType,
    final Mode mode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `String` | Template, Required | Akoya major version number. Do not use minor version numbers. For instance, use v2 and not v2.2 |
| `providerId` | `String` | Template, Required | Id of provider |
| `accountId` | `String` | Template, Required | Account Identifier |
| `startTime` | `LocalDateTime` | Query, Optional | ISO 8601 date format in UTC time zone. If blank, the default value (current date - 15 calendar days) is used. If a value is specified, endTime is required. |
| `endTime` | `LocalDateTime` | Query, Optional | ISO 8601 date format in UTC time zone. If blank, the default value (current date) is used. If a value is specified, startTime is required. |
| `offset` | `String` | Query, Optional | The number of items to skip before the first in the response. The default is 0.<br><br>**Default**: `"0"` |
| `limit` | `Integer` | Query, Optional | The maximum number of items to be returned in the response. The default is 50.<br><br>**Default**: `50` |
| `xAkoyaInteractionType` | [`XAkoyaInteractionType`](../../doc/models/x-akoya-interaction-type.md) | Header, Optional | Optional but recommended header to include with each data request.<br>Allowed values are `user` or `batch`.<br>`user` indicates a request is prompted by an end-user action.<br>`batch` indicates the request is part of a batch process. |
| `mode` | [`Mode`](../../doc/models/mode.md) | Query, Optional | BETA. Default is raw. Use standard for FDX-aligned, standardized data values. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionsEntity`](../../doc/models/transactions-entity.md).

## Example Usage

```java
String version = "v2";
String providerId = "mikomo";
String accountId = ":accountId";
LocalDateTime startTime = DateTimeHelper.fromRfc8601DateTime("03/30/2020 04:00:00");
LocalDateTime endTime = DateTimeHelper.fromRfc8601DateTime("03/30/2021 04:00:00");
String offset = "0";
Integer limit = 50;
XAkoyaInteractionType xAkoyaInteractionType = XAkoyaInteractionType.BATCH;
Mode mode = Mode.RAW;

transactionsController.getTransactionsAsync(version, providerId, accountId, startTime, endTime, offset, limit, xAkoyaInteractionType, mode).thenAccept(result -> {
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
  "links": {
    "prev": {
      "href": "/transactions/v2/mikomo/33fbd9e5-9cc3-3d7d-15b3-70d97d87ca1d?endTime=2021-02-26T00%3A00%3A00Z&limit=5&offset=0&startTime=2019-02-26T00%3A00%3A00Z"
    }
  },
  "transactions": [
    {
      "depositTransaction": {
        "accountId": "33fbd9e5-9cc3-3d7d-15b3-70d97d87ca1d",
        "amount": 0.29,
        "debitCreditMemo": "CREDIT",
        "description": "Interest Paid This Period",
        "postedTimestamp": "2021-01-27T00:00:00Z",
        "status": "POSTED",
        "transactionId": "22ef95ee-6127-382d-a28c-5b8b7a15d2eb",
        "transactionTimestamp": "2021-01-27T00:00:00Z",
        "transactionType": "INTEREST"
      }
    },
    {
      "depositTransaction": {
        "accountId": "33fbd9e5-9cc3-3d7d-15b3-70d97d87ca1d",
        "amount": 0.13,
        "debitCreditMemo": "CREDIT",
        "description": "Interest Paid This Period",
        "postedTimestamp": "2021-02-24T00:00:00Z",
        "status": "POSTED",
        "transactionId": "f3fced9d-a7a2-4194-5a17-a2a9b09ff64a",
        "transactionTimestamp": "2021-02-24T00:00:00Z",
        "transactionType": "INTEREST"
      }
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 401 | 602 - Customer not authorized | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 404 | 701 - Account not found | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 406 | 1203 - Content Type not Supported | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 429 | 1207 - Too many requests | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 500 | 500 - Internal server error | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 501 | 1106 - Version not supported or not implemented | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 503 | 503 - System is down for maintenance | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |

