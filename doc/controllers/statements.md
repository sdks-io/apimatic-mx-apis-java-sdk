# Statements

With Statements, you can retrieve a user's monthly account statements in PDF format. This data can be used for solutions like personal financial management or risk analysis.

```java
StatementsApi statementsApi = client.getStatementsApi();
```

## Class Name

`StatementsApi`

## Methods

* [Fetch Statements](../../doc/controllers/statements.md#fetch-statements)
* [List Statements by Member](../../doc/controllers/statements.md#list-statements-by-member)
* [Read Statement by Member](../../doc/controllers/statements.md#read-statement-by-member)
* [Download Statement PDF](../../doc/controllers/statements.md#download-statement-pdf)


# Fetch Statements

Use this endpoint to fetch the statements associated with a particular member.

```java
CompletableFuture<ApiResponse<MemberResponseBody>> fetchStatementsAsync(
    final String acceptVersion,
    final String memberIdentifier,
    final String userIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `memberIdentifier` | `String` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String memberIdentifier = "member_identifier8";
String userIdentifier = "user_identifier6";

statementsApi.fetchStatementsAsync(acceptVersion, memberIdentifier, userIdentifier).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Statements by Member

Use this endpoint to get an array of available statements.

```java
CompletableFuture<ApiResponse<StatementsResponseBody>> listStatementsByMemberAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`StatementsResponseBody`](../../doc/models/statements-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

statementsApi.listStatementsByMemberAsync(acceptVersion, memberGuid, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Statement by Member

Use this endpoint to read a JSON representation of the statement.

```java
CompletableFuture<ApiResponse<StatementResponseBody>> readStatementByMemberAsync(
    final String acceptVersion,
    final String memberGuid,
    final String statementGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |
| `statementGuid` | `String` | Template, Required | The unique id for a `statement`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`StatementResponseBody`](../../doc/models/statement-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String statementGuid = "STA-737a344b-caae-0f6e-1384-01f52e75dcb1";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

statementsApi.readStatementByMemberAsync(acceptVersion, memberGuid, statementGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Download Statement PDF

Use this endpoint to download a specified statement PDF.

```java
CompletableFuture<ApiResponse<DynamicResponse>> downloadStatementPdfAsync(
    final String acceptVersion,
    final String memberGuid,
    final String statementGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |
| `statementGuid` | `String` | Template, Required | The unique id for a `statement`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `DynamicResponse`.

## Example Usage

```java
String acceptVersion = "v20250224";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String statementGuid = "STA-737a344b-caae-0f6e-1384-01f52e75dcb1";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

statementsApi.downloadStatementPdfAsync(acceptVersion, memberGuid, statementGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

