# Achreturn

```java
AchreturnApi achreturnApi = client.getAchreturnApi();
```

## Class Name

`AchreturnApi`

## Methods

* [Read ACH Retrun](../../doc/controllers/achreturn.md#read-ach-retrun)
* [List ACH Retruns](../../doc/controllers/achreturn.md#list-ach-retruns)
* [Create ACH Return](../../doc/controllers/achreturn.md#create-ach-return)


# Read ACH Retrun

:::warning
The features documented here are in a beta state, and this documentation is considered draft material subject to frequent change.
:::
Use this endpoint to get an ACH return by its `guid` or `id`.

```java
CompletableFuture<ApiResponse<AchReturnResponseBody>> readAchRetrunAsync(
    final String achReturnGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `achReturnGuid` | `String` | Template, Required | The unique identifier (`guid`) for the ACH return. Defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AchReturnResponseBody`](../../doc/models/ach-return-response-body.md).

## Example Usage

```java
String achReturnGuid = "ach_return_guid2";

achreturnApi.readAchRetrunAsync(achReturnGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List ACH Retruns

:::warning
The features documented here are in a beta state, and this documentation is considered draft material subject to frequent change.
:::
Use this endpoint to get all ACH returns.

```java
CompletableFuture<ApiResponse<AchReturnsResponseBody>> listAchRetrunsAsync(
    final String institutionGuid,
    final String returnedAt,
    final String resolvedStatusAt,
    final String returnCode,
    final String returnStatus,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `institutionGuid` | `String` | Query, Optional | The identifier for the institution associated with the ACH return. Defined by MX. |
| `returnedAt` | `String` | Query, Optional | The date and time when the return was reported by the Receiving Financial Depository Institution (RDFI) in ISO 8601 format without timestamp. |
| `resolvedStatusAt` | `String` | Query, Optional | The date and time when the return was resolved by the Receiving Financial Depository Institution (RDFI) in ISO 8601 format without timestamp |
| `returnCode` | `String` | Query, Optional | The associated ACH return code and notice of change code. See [Return Codes](/api-reference/platform-api/reference/ach-return-fields/#return-codes) for a complete list. |
| `returnStatus` | `String` | Query, Optional | The status of the return. See [Return Statuses](/api-reference/platform-api/reference/ach-return-fields/#return-status) for a complete list. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AchReturnsResponseBody`](../../doc/models/ach-returns-response-body.md).

## Example Usage

```java
String returnedAt = "02/13/2025 18:09:00";
String resolvedStatusAt = "02/13/2025 18:09:00";
String returnStatus = "SUBMITTED";
Integer page = 1;
Integer recordsPerPage = 10;

achreturnApi.listAchRetrunsAsync(null, returnedAt, resolvedStatusAt, null, returnStatus, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create ACH Return

:::warning
The features documented here are in a beta state, and this documentation is considered draft material subject to frequent change.
:::

Use this endpoint to create an ACH return in our system.

```java
CompletableFuture<ApiResponse<AchReturnResponseBody>> createAchReturnAsync(
    final AchReturnCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AchReturnCreateRequestBody`](../../doc/models/ach-return-create-request-body.md) | Body, Required | ACH return object to be created. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AchReturnResponseBody`](../../doc/models/ach-return-response-body.md).

## Example Usage

```java
AchReturnCreateRequestBody body = new AchReturnCreateRequestBody.Builder()
    .build();

achreturnApi.createAchReturnAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

