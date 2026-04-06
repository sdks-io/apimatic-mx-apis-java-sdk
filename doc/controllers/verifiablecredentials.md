# Verifiablecredentials

```java
VerifiablecredentialsApi verifiablecredentialsApi = client.getVerifiablecredentialsApi();
```

## Class Name

`VerifiablecredentialsApi`

## Methods

* [Get Identity Data](../../doc/controllers/verifiablecredentials.md#get-identity-data)
* [Get Accounts Data](../../doc/controllers/verifiablecredentials.md#get-accounts-data)
* [Get Transactions Data](../../doc/controllers/verifiablecredentials.md#get-transactions-data)


# Get Identity Data

Get an MX-issued verifiable credential of a user's identity data.

```java
CompletableFuture<ApiResponse<VcResponse>> getIdentityDataAsync(
    final String acceptVersion,
    final String userGuid,
    final String memberGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`VcResponse`](../../doc/models/vc-response.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";

verifiablecredentialsApi.getIdentityDataAsync(acceptVersion, userGuid, memberGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Accounts Data

Get an MX-issued verifiable credential of a user's accounts data.

```java
CompletableFuture<ApiResponse<VcResponse>> getAccountsDataAsync(
    final String acceptVersion,
    final String userGuid,
    final String memberGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`VcResponse`](../../doc/models/vc-response.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";

verifiablecredentialsApi.getAccountsDataAsync(acceptVersion, userGuid, memberGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Transactions Data

Get an MX-issued verifiable credential of a user's transaction data.

```java
CompletableFuture<ApiResponse<VcResponse>> getTransactionsDataAsync(
    final String acceptVersion,
    final String userGuid,
    final String accountGuid,
    final String startTime,
    final String endTime)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `accountGuid` | `String` | Template, Required | The unique id for an `account`. |
| `startTime` | `String` | Query, Optional | Filter transactions from this date. Must be in the format YYYY-MM-DD. The range is limited to 1 year. |
| `endTime` | `String` | Query, Optional | Filter transactions to this date. Must be in the format YYYY-MM-DD. The range is limited to 1 year. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`VcResponse`](../../doc/models/vc-response.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
String startTime = "2015-09-20";
String endTime = "2015-09-20";

verifiablecredentialsApi.getTransactionsDataAsync(acceptVersion, userGuid, accountGuid, startTime, endTime).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

