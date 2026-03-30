# Statements

Statements

```java
StatementsController statementsController = client.getStatementsController();
```

## Class Name

`StatementsController`

## Methods

* [Get-Statement-List](../../doc/controllers/statements.md#get-statement-list)
* [Get-Statements](../../doc/controllers/statements.md#get-statements)


# Get-Statement-List

Retrieve a list of available statements for the end-user's consented accounts. You may request a date range of up to two years of historical statements (maximum date ranges vary by provider).

The paginated response includes an array of statement information with the end-user's account id and statement details such as statement id, date, description, and status. The results also include links to GET the statement image.

```java
CompletableFuture<ApiResponse<AnArrayOfStatements>> getStatementListAsync(
    final String accountId,
    final String version,
    final String providerId,
    final LocalDate startTime,
    final LocalDate endTime,
    final String offset,
    final Integer limit,
    final XAkoyaInteractionType xAkoyaInteractionType)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `String` | Template, Required | Account Identifier |
| `version` | `String` | Template, Required | Akoya major version number. Do not use minor version numbers. For instance, use v2 and not v2.2 |
| `providerId` | `String` | Template, Required | Id of provider |
| `startTime` | `LocalDate` | Query, Optional | Start date for use in retrieval of statements (ISO 8601) |
| `endTime` | `LocalDate` | Query, Optional | End date for use in retrieval of statements (ISO 8601) |
| `offset` | `String` | Query, Optional | The number of items to skip before the first in the response. The default is 0.<br><br>**Default**: `"0"` |
| `limit` | `Integer` | Query, Optional | The maximum number of items to be returned in the response. The default is 50.<br><br>**Default**: `50` |
| `xAkoyaInteractionType` | [`XAkoyaInteractionType`](../../doc/models/x-akoya-interaction-type.md) | Header, Optional | Optional but recommended header to include with each data request.<br>Allowed values are `user` or `batch`.<br>`user` indicates a request is prompted by an end-user action.<br>`batch` indicates the request is part of a batch process. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AnArrayOfStatements`](../../doc/models/an-array-of-statements.md).

## Example Usage

```java
String accountId = ":accountId";
String version = "v2";
String providerId = "mikomo";
LocalDate startTime = DateTimeHelper.fromSimpleDate("2020-03-30");
LocalDate endTime = DateTimeHelper.fromSimpleDate("2021-03-30");
String offset = "0";
Integer limit = 50;
XAkoyaInteractionType xAkoyaInteractionType = XAkoyaInteractionType.BATCH;

statementsController.getStatementListAsync(accountId, version, providerId, startTime, endTime, offset, limit, xAkoyaInteractionType).thenAccept(result -> {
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Start or end date value is not in the ISO 8601 format | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 404 | 404 - Not found | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 500 | 500 - Internal server error | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 501 | 1106 - Version not supported or not implemented | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 503 | 503 - System is down for maintenance | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |


# Get-Statements

Retrieve a specific account statement file. Use [HTTP Accept request-header](https://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html) to specify desired content types.

For the initial launch, only PDF statements are supported. PDFs are returned in the response.

### cURL request

We recommend using the auto-generated cURL request with the {idToken}, accountId, providerId, statementId, and version with an added cURL parameter to return the output to a file. For example:

```curl
curl --request GET --url https://sandbox-products.ddp.akoya.com/statements/v2/mikomo/513815781465/P9CvLPKDaFRMbNDkhu1 --header "accept: application/pdf" --header "authorization: Bearer {idtoken}" --output example.pdf
```

```java
CompletableFuture<ApiResponse<DynamicResponse>> getStatementsAsync(
    final String accountId,
    final String version,
    final String providerId,
    final String statementId,
    final XAkoyaInteractionType xAkoyaInteractionType)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `String` | Template, Required | Account Identifier |
| `version` | `String` | Template, Required | Akoya major version number. Do not use minor version numbers. For instance, use v2 and not v2.2 |
| `providerId` | `String` | Template, Required | Id of provider |
| `statementId` | `String` | Template, Required | Statement Identifier |
| `xAkoyaInteractionType` | [`XAkoyaInteractionType`](../../doc/models/x-akoya-interaction-type.md) | Header, Optional | Optional but recommended header to include with each data request.<br>Allowed values are `user` or `batch`.<br>`user` indicates a request is prompted by an end-user action.<br>`batch` indicates the request is part of a batch process. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `DynamicResponse`.

## Example Usage

```java
String accountId = ":accountId";
String version = "v2";
String providerId = "mikomo";
String statementId = "statementId";
XAkoyaInteractionType xAkoyaInteractionType = XAkoyaInteractionType.BATCH;

statementsController.getStatementsAsync(accountId, version, providerId, statementId, xAkoyaInteractionType).thenAccept(result -> {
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Statement is processing and is not yet available | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 404 | When account is present with no statements in it | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 406 | 1203 - Content Type not Supported | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 500 | 500 - Internal server error | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 501 | 1106 - Version not supported or not implemented | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |
| 503 | 503 - System is down for maintenance | [`ErrorEntityException`](../../doc/models/error-entity-exception.md) |

