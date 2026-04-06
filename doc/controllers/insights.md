# Insights

Use these endpoints to build customizable user experiences in UIs powered by our Financial Insights data.

With Financial Insights, your users will receive personalized insights based on their transaction history.

Want to learn more about the product? See [Financial Insights](docs.mx.com/products/experience/insights).

Looking for a guide to use these endpoints? See [Build Your Own Insights UI](docs.mx.com/products/experience/insights/integration-guides/insights-api-guide).

```java
InsightsApi insightsApi = client.getInsightsApi();
```

## Class Name

`InsightsApi`

## Methods

* [List Insights by Account](../../doc/controllers/insights.md#list-insights-by-account)
* [List Insights User](../../doc/controllers/insights.md#list-insights-user)
* [List Categories Insight](../../doc/controllers/insights.md#list-categories-insight)
* [List Accounts Insight](../../doc/controllers/insights.md#list-accounts-insight)
* [List Merchants Insight](../../doc/controllers/insights.md#list-merchants-insight)
* [List Scheduled Payments Insight](../../doc/controllers/insights.md#list-scheduled-payments-insight)
* [List Transactions Insight](../../doc/controllers/insights.md#list-transactions-insight)
* [Read Insight User](../../doc/controllers/insights.md#read-insight-user)
* [Update Insight](../../doc/controllers/insights.md#update-insight)
* [List Insights by Transaction](../../doc/controllers/insights.md#list-insights-by-transaction)


# List Insights by Account

Use this endpoint to list all insights associated with an account GUID.

```java
CompletableFuture<ApiResponse<InsightsResponseBody>> listInsightsByAccountAsync(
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
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`InsightsResponseBody`](../../doc/models/insights-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

insightsApi.listInsightsByAccountAsync(acceptVersion, accountGuid, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Insights User

Use this endpoint to list all the insights associated with the user.

```java
CompletableFuture<ApiResponse<InsightsResponseBody>> listInsightsUserAsync(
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
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`InsightsResponseBody`](../../doc/models/insights-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

insightsApi.listInsightsUserAsync(acceptVersion, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Categories Insight

Use this endpoint to list all the categories associated with the insight.

```java
CompletableFuture<ApiResponse<CategoriesResponseBody>> listCategoriesInsightAsync(
    final String acceptVersion,
    final String userGuid,
    final String insightGuid,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `String` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CategoriesResponseBody`](../../doc/models/categories-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String insightGuid = "BET-1234-abcd";
Integer page = 1;
Integer recordsPerPage = 10;

insightsApi.listCategoriesInsightAsync(acceptVersion, userGuid, insightGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Accounts Insight

Use this endpoint to list all the accounts associated with the insight.

```java
CompletableFuture<ApiResponse<AccountsResponseBody>> listAccountsInsightAsync(
    final String acceptVersion,
    final String userGuid,
    final String insightGuid,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `String` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AccountsResponseBody`](../../doc/models/accounts-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String insightGuid = "BET-1234-abcd";
Integer page = 1;
Integer recordsPerPage = 10;

insightsApi.listAccountsInsightAsync(acceptVersion, userGuid, insightGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Merchants Insight

Use this endpoint to list all the merchants associated with the insight.

```java
CompletableFuture<ApiResponse<MerchantsResponseBody>> listMerchantsInsightAsync(
    final String acceptVersion,
    final String userGuid,
    final String insightGuid,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `String` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MerchantsResponseBody`](../../doc/models/merchants-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String insightGuid = "BET-1234-abcd";
Integer page = 1;
Integer recordsPerPage = 10;

insightsApi.listMerchantsInsightAsync(acceptVersion, userGuid, insightGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Scheduled Payments Insight

Use this endpoint to list all the scheduled payments associated with the insight.

```java
CompletableFuture<ApiResponse<ScheduledPaymentsResponseBody>> listScheduledPaymentsInsightAsync(
    final String acceptVersion,
    final String userGuid,
    final String insightGuid,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `String` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ScheduledPaymentsResponseBody`](../../doc/models/scheduled-payments-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String insightGuid = "BET-1234-abcd";
Integer page = 1;
Integer recordsPerPage = 10;

insightsApi.listScheduledPaymentsInsightAsync(acceptVersion, userGuid, insightGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Transactions Insight

Use this endpoint to list all the transactions associated with the insight.

```java
CompletableFuture<ApiResponse<TransactionsResponseBody>> listTransactionsInsightAsync(
    final String acceptVersion,
    final String userGuid,
    final String insightGuid,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `String` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionsResponseBody`](../../doc/models/transactions-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String insightGuid = "BET-1234-abcd";
Integer page = 1;
Integer recordsPerPage = 10;

insightsApi.listTransactionsInsightAsync(acceptVersion, userGuid, insightGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Insight User

Use this endpoint to read the attributes of an insight according to its unique GUID.

```java
CompletableFuture<ApiResponse<InsightResponseBody>> readInsightUserAsync(
    final String acceptVersion,
    final String userGuid,
    final String insightGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `String` | Template, Required | The unique identifier for the insight. Defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`InsightResponseBody`](../../doc/models/insight-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String insightGuid = "BET-1234-abcd";

insightsApi.readInsightUserAsync(acceptVersion, userGuid, insightGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Insight

Use this endpoint to update the attributes of an insight according to its unique GUID.

```java
CompletableFuture<ApiResponse<InsightResponse>> updateInsightAsync(
    final String acceptVersion,
    final String userGuid,
    final String insightGuid,
    final InsightUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `String` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `body` | [`InsightUpdateRequestBody`](../../doc/models/insight-update-request-body.md) | Body, Required | The insight to be updated (None of these parameters are required, but the user object cannot be empty.) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`InsightResponse`](../../doc/models/insight-response.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String insightGuid = "BET-1234-abcd";
InsightUpdateRequestBody body = new InsightUpdateRequestBody.Builder()
    .build();

insightsApi.updateInsightAsync(acceptVersion, userGuid, insightGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Insights by Transaction

Use this endpoint to list all insights associated with a transaction GUID.

```java
CompletableFuture<ApiResponse<InsightsResponseBody>> listInsightsByTransactionAsync(
    final String acceptVersion,
    final String transactionGuid,
    final String userGuid,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `transactionGuid` | `String` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`InsightsResponseBody`](../../doc/models/insights-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String transactionGuid = "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

insightsApi.listInsightsByTransactionAsync(acceptVersion, transactionGuid, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

