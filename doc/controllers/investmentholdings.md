# Investmentholdings

```java
InvestmentholdingsApi investmentholdingsApi = client.getInvestmentholdingsApi();
```

## Class Name

`InvestmentholdingsApi`

## Methods

* [List Holdings by Member](../../doc/controllers/investmentholdings.md#list-holdings-by-member)
* [List Holdings](../../doc/controllers/investmentholdings.md#list-holdings)
* [Read Holding](../../doc/controllers/investmentholdings.md#read-holding)
* [List Holdings by Account](../../doc/controllers/investmentholdings.md#list-holdings-by-account)
* [Deactivate User](../../doc/controllers/investmentholdings.md#deactivate-user)


# List Holdings by Member

This endpoint lists all holdings associated with the specified member.

```java
CompletableFuture<ApiResponse<InvestmentHoldingsResponseBody>> listHoldingsByMemberAsync(
    final String acceptVersion,
    final String memberGuid,
    final String userGuid,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`InvestmentHoldingsResponseBody`](../../doc/models/investment-holdings-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

investmentholdingsApi.listHoldingsByMemberAsync(acceptVersion, memberGuid, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Holdings

This endpoint lists all holdings associated with the user across all accounts.

```java
CompletableFuture<ApiResponse<InvestmentHoldingsResponseBody>> listHoldingsAsync(
    final String acceptVersion,
    final String userGuid,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`InvestmentHoldingsResponseBody`](../../doc/models/investment-holdings-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

investmentholdingsApi.listHoldingsAsync(acceptVersion, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Holding

Use this endpoint to read the attributes of a specific `holding`.

```java
CompletableFuture<ApiResponse<InvestmentHoldingResponseBody>> readHoldingAsync(
    final String acceptVersion,
    final String holdingGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `holdingGuid` | `String` | Template, Required | The unique id for a `holding`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`InvestmentHoldingResponseBody`](../../doc/models/investment-holding-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String holdingGuid = "HOL-d65683e8-9eab-26bb-bcfd-ced159c9abe2";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

investmentholdingsApi.readHoldingAsync(acceptVersion, holdingGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Holdings by Account

This endpoint lists all holdings associated with the particular account defined.

```java
CompletableFuture<ApiResponse<InvestmentHoldingsResponseBody>> listHoldingsByAccountAsync(
    final String acceptVersion,
    final String accountGuid,
    final String userGuid,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accountGuid` | `String` | Template, Required | The unique id for an `account`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`InvestmentHoldingsResponseBody`](../../doc/models/investment-holdings-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

investmentholdingsApi.listHoldingsByAccountAsync(acceptVersion, accountGuid, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Deactivate User

This endpoint deactivates the specific user from the `/investment_holdings` product. To reactivate a user, use any of the current `/investment_holding` endpoints.

```java
CompletableFuture<ApiResponse<InvestmentHoldingsDeactivation>> deactivateUserAsync(
    final String acceptVersion,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`InvestmentHoldingsDeactivation`](../../doc/models/investment-holdings-deactivation.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

investmentholdingsApi.deactivateUserAsync(acceptVersion, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

