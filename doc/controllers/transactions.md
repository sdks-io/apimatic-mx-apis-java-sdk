# Transactions

Transactions represent any instance in which money moves into or out of an account. This could be a purchase at a business, a payroll deposit, a transfer from one account to another, an ATM withdrawal, and so on.

Transactions are created automatically when a member is successfully aggregated.

Each `transaction` belongs to only one `account`.

For more info, see [Transactions Overview](docs.mx.com/api-reference/reference/transactions).

```java
TransactionsApi transactionsApi = client.getTransactionsApi();
```

## Class Name

`TransactionsApi`

## Methods

* [Enhance Transactions](../../doc/controllers/transactions.md#enhance-transactions)
* [Create Manual Transaction](../../doc/controllers/transactions.md#create-manual-transaction)
* [List Transactions by Account](../../doc/controllers/transactions.md#list-transactions-by-account)
* [List Transactions by Account per Member](../../doc/controllers/transactions.md#list-transactions-by-account-per-member)
* [Extend History](../../doc/controllers/transactions.md#extend-history)
* [List Transactions by Member](../../doc/controllers/transactions.md#list-transactions-by-member)
* [List Transactions by Tag](../../doc/controllers/transactions.md#list-transactions-by-tag)
* [Delete Transaction Rule](../../doc/controllers/transactions.md#delete-transaction-rule)
* [List Transactions](../../doc/controllers/transactions.md#list-transactions)
* [Read Transaction](../../doc/controllers/transactions.md#read-transaction)
* [Update Transaction](../../doc/controllers/transactions.md#update-transaction)
* [Delete Manual Transactions](../../doc/controllers/transactions.md#delete-manual-transactions)
* [Read Transaction by Account](../../doc/controllers/transactions.md#read-transaction-by-account)
* [Update Transaction by Account](../../doc/controllers/transactions.md#update-transaction-by-account)
* [Repeating Transactions](../../doc/controllers/transactions.md#repeating-transactions)
* [Specific Repeating Transaction](../../doc/controllers/transactions.md#specific-repeating-transaction)
* [Delete Split Transactions](../../doc/controllers/transactions.md#delete-split-transactions)
* [Create Split Transactions](../../doc/controllers/transactions.md#create-split-transactions)
* [Delete Split Transactionsby Account](../../doc/controllers/transactions.md#delete-split-transactionsby-account)
* [Create Split Transactionsby Account](../../doc/controllers/transactions.md#create-split-transactionsby-account)


# Enhance Transactions

Use this endpoint to categorize, cleanse, and classify transactions. These transactions are not  persisted or stored on the MX platform. <br /><br />For more information on returned data, please  see the [Enhanced Transactions fields guide](/api-reference/platform-api/reference/transactions-overview#enhanced-transactions).

```java
CompletableFuture<ApiResponse<EnhanceTransactionsResponseBody>> enhanceTransactionsAsync(
    final String acceptVersion,
    final EnhanceTransactionsRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `body` | [`EnhanceTransactionsRequestBody`](../../doc/models/enhance-transactions-request-body.md) | Body, Required | Transaction object to be enhanced |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`EnhanceTransactionsResponseBody`](../../doc/models/enhance-transactions-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
EnhanceTransactionsRequestBody body = new EnhanceTransactionsRequestBody.Builder()
    .build();

transactionsApi.enhanceTransactionsAsync(acceptVersion, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Manual Transaction

This endpoint can only be used to create manual transactions that are under a manual account. This endpoint accepts the optional MX-Skip-Webhook header and `skip_webhook` parameter.

```java
CompletableFuture<ApiResponse<TransactionCreateResponseBody>> createManualTransactionAsync(
    final String acceptVersion,
    final String userGuid,
    final String accountGuid,
    final TransactionCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `accountGuid` | `String` | Template, Required | The unique id for an `account`. |
| `body` | [`TransactionCreateRequestBody`](../../doc/models/transaction-create-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionCreateResponseBody`](../../doc/models/transaction-create-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
TransactionCreateRequestBody body = new TransactionCreateRequestBody.Builder()
    .build();

transactionsApi.createManualTransactionAsync(acceptVersion, userGuid, accountGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Transactions by Account

Requests to this endpoint return a list of transactions associated with the specified account. <br /><br /> Enhanced transaction data may be requested using the `includes` parameter. To use this optional parameter,  the value should include the optional metadata requested such as `repeating_transactions`, `merchants`,  `classifications`, `geolocations`. For more information, see the [Optional Enhancement Query Parameter guide](/api-reference/platform-api/reference/transactions-overview#enhanced-transactions#optional-enhancement-query-parameter).

```java
CompletableFuture<ApiResponse<TransactionsResponseBodyIncludes>> listTransactionsByAccountAsync(
    final String acceptVersion,
    final String userGuid,
    final String accountGuid,
    final Integer page,
    final Integer recordsPerPage,
    final String fromDate,
    final String toDate,
    final String fromCreatedAt,
    final String toCreatedAt,
    final String fromUpdatedAt,
    final String toUpdatedAt,
    final String includes)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `accountGuid` | `String` | Template, Required | The unique id for an `account`. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `fromDate` | `String` | Query, Optional | Filter transactions from this date. This only supports unix timestamp format. Defaults to 120 days ago if not provided. |
| `toDate` | `String` | Query, Optional | Filter transactions to this date (at midnight). This only supports unix timestamp format. Defaults to 5 days forward from the day the request is made to capture pending transactions. |
| `fromCreatedAt` | `String` | Query, Optional | Filter transactions from the date the transaction was created. This only supports unix timestamp format. |
| `toCreatedAt` | `String` | Query, Optional | Filter transaction to the date in which the transaction was created. This only supports unix timestamp format. |
| `fromUpdatedAt` | `String` | Query, Optional | Filter transactions from the date in which the transaction was updated. This only supports unix timestamp format. |
| `toUpdatedAt` | `String` | Query, Optional | Filter transactions to the date in which the transaction was updated. This only supports unix timestamp format. |
| `includes` | `String` | Query, Optional | Options for enhanced transactions. This query parameter is optional. Possible additional metadata: `repeating_transactions`, `merchants`, `classifications`, `geolocations`. The query value is format sensitive. To retrieve all available enhancements, append:<br><br>`?includes=repeating_transactions,merchants,classifications,geolocations`.<br><br>The query options may be combined to specific enhancements. For example, to request Repeating Transactions and Geolocation data, use:<br><br>`?includes=repeating_transactions,geolocations`.<br><br>- Repeating Transactions: Identifies transactions with predictable recurrence patterns (e.g., Bill, Income, Subscription).<br>- Merchants: Enriches transactions with merchant name.<br>- Classifications: Provides more insight into the type of money movement that is occurring on the transaction, whether it be retail or investments.<br>- Geolocation: Provides geographic metadata. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionsResponseBodyIncludes`](../../doc/models/transactions-response-body-includes.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
Integer page = 1;
Integer recordsPerPage = 10;
String fromDate = "1666936800";
String toDate = "1698472800";
String fromCreatedAt = "1666936800";
String toCreatedAt = "1698472800";
String fromUpdatedAt = "1666936800";
String toUpdatedAt = "1698472800";
String includes = "repeating_transactions,merchants,classifications,geolocations";

transactionsApi.listTransactionsByAccountAsync(acceptVersion, userGuid, accountGuid, page, recordsPerPage, fromDate, toDate, fromCreatedAt, toCreatedAt, fromUpdatedAt, toUpdatedAt, includes).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Transactions by Account per Member

Requests to this endpoint return a list of transactions associated with the specified account. <br /><br /> Enhanced transaction data may be requested using the `includes` parameter. To use this optional parameter,  the value should include the optional metadata requested such as `repeating_transactions`, `merchants`,  `classifications`, `geolocations`. For more information, see the [Optional Enhancement Query Parameter guide](/api-reference/platform-api/reference/transactions-overview#enhanced-transactions#optional-enhancement-query-parameter).

```java
CompletableFuture<ApiResponse<TransactionsResponseBodyIncludes>> listTransactionsByAccountPerMemberAsync(
    final String acceptVersion,
    final String userIdentifier,
    final String accountIdentifier,
    final String memberIdentifier,
    final Integer page,
    final Integer recordsPerPage,
    final String fromDate,
    final String toDate,
    final String fromCreatedAt,
    final String toCreatedAt,
    final String fromUpdatedAt,
    final String toUpdatedAt,
    final String includes)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `accountIdentifier` | `String` | Template, Required | Use either the account `id` you defined or the MX-defined account `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `String` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `fromDate` | `String` | Query, Optional | Filter transactions from this date. This only supports unix timestamp format. Defaults to 120 days ago if not provided. |
| `toDate` | `String` | Query, Optional | Filter transactions to this date (at midnight). This only supports unix timestamp format. Defaults to 5 days forward from the day the request is made to capture pending transactions. |
| `fromCreatedAt` | `String` | Query, Optional | Filter transactions from the date the transaction was created. This only supports unix timestamp format. |
| `toCreatedAt` | `String` | Query, Optional | Filter transaction to the date in which the transaction was created. This only supports unix timestamp format. |
| `fromUpdatedAt` | `String` | Query, Optional | Filter transactions from the date in which the transaction was updated. This only supports unix timestamp format. |
| `toUpdatedAt` | `String` | Query, Optional | Filter transactions to the date in which the transaction was updated. This only supports unix timestamp format. |
| `includes` | `String` | Query, Optional | Options for enhanced transactions. This query parameter is optional. Possible additional metadata: `repeating_transactions`, `merchants`, `classifications`, `geolocations`. The query value is format sensitive. To retrieve all available enhancements, append:<br><br>`?includes=repeating_transactions,merchants,classifications,geolocations`.<br><br>The query options may be combined to specific enhancements. For example, to request Repeating Transactions and Geolocation data, use:<br><br>`?includes=repeating_transactions,geolocations`.<br><br>- Repeating Transactions: Identifies transactions with predictable recurrence patterns (e.g., Bill, Income, Subscription).<br>- Merchants: Enriches transactions with merchant name.<br>- Classifications: Provides more insight into the type of money movement that is occurring on the transaction, whether it be retail or investments.<br>- Geolocation: Provides geographic metadata. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionsResponseBodyIncludes`](../../doc/models/transactions-response-body-includes.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userIdentifier = "user_identifier6";
String accountIdentifier = "account_identifier0";
String memberIdentifier = "member_identifier8";
Integer page = 1;
Integer recordsPerPage = 10;
String fromDate = "1666936800";
String toDate = "1698472800";
String fromCreatedAt = "1666936800";
String toCreatedAt = "1698472800";
String fromUpdatedAt = "1666936800";
String toUpdatedAt = "1698472800";
String includes = "repeating_transactions,merchants,classifications,geolocations";

transactionsApi.listTransactionsByAccountPerMemberAsync(acceptVersion, userIdentifier, accountIdentifier, memberIdentifier, page, recordsPerPage, fromDate, toDate, fromCreatedAt, toCreatedAt, fromUpdatedAt, toUpdatedAt, includes).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Extend History

Some institutions allow developers to access an extended transaction history with up to 24 months of data associated with a particular member. The process for fetching and then reading this extended transaction history is much like standard aggregation, and it may trigger multi-factor authentication.

```java
CompletableFuture<ApiResponse<MemberResponseBody>> extendHistoryAsync(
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

transactionsApi.extendHistoryAsync(acceptVersion, memberIdentifier, userIdentifier).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Transactions by Member

Requests to this endpoint return a list of transactions associated with the specified  `member`, across all accounts associated with that `member`. <br /><br />Enhanced transaction data  may be requested using the `includes` parameter. To use this optional parameter, the value should  include the optional metadata requested such as `repeating_transactions`, `merchants`, `classifications`,  `geolocations`. For more information, see the [Optional Enhancement Query Parameter guide](/api-reference/platform-api/reference/transactions-overview#enhanced-transactions#optional-enhancement-query-parameter).

```java
CompletableFuture<ApiResponse<TransactionsResponseBodyIncludes>> listTransactionsByMemberAsync(
    final String acceptVersion,
    final String userIdentifier,
    final String memberIdentifier,
    final Integer page,
    final Integer recordsPerPage,
    final String fromDate,
    final String toDate,
    final String fromCreatedAt,
    final String toCreatedAt,
    final String fromTimestamp,
    final String toTimestamp,
    final String fromUpdatedAt,
    final String toUpdatedAt,
    final String includes)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `String` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `fromDate` | `String` | Query, Optional | Filter transactions from this date. This only supports unix timestamp format. Defaults to 120 days ago if not provided. |
| `toDate` | `String` | Query, Optional | Filter transactions to this date (at midnight). This only supports unix timestamp format. Defaults to 5 days forward from the day the request is made to capture pending transactions. |
| `fromCreatedAt` | `String` | Query, Optional | Filter transactions from the date the transaction was created. This only supports unix timestamp format. |
| `toCreatedAt` | `String` | Query, Optional | Filter transaction to the date in which the transaction was created. This only supports unix timestamp format. |
| `fromTimestamp` | `String` | Query, Optional | Filter transactions from the date the transaction was created. This only supports unix timestamp format. |
| `toTimestamp` | `String` | Query, Optional | Filter transaction to the date in which the transaction was created. This only supports unix timestamp format. |
| `fromUpdatedAt` | `String` | Query, Optional | Filter transactions from the date in which the transaction was updated. This only supports unix timestamp format. |
| `toUpdatedAt` | `String` | Query, Optional | Filter transactions to the date in which the transaction was updated. This only supports unix timestamp format. |
| `includes` | `String` | Query, Optional | Options for enhanced transactions. This query parameter is optional. Possible additional metadata: `repeating_transactions`, `merchants`, `classifications`, `geolocations`. The query value is format sensitive. To retrieve all available enhancements, append:<br><br>`?includes=repeating_transactions,merchants,classifications,geolocations`.<br><br>The query options may be combined to specific enhancements. For example, to request Repeating Transactions and Geolocation data, use:<br><br>`?includes=repeating_transactions,geolocations`.<br><br>- Repeating Transactions: Identifies transactions with predictable recurrence patterns (e.g., Bill, Income, Subscription).<br>- Merchants: Enriches transactions with merchant name.<br>- Classifications: Provides more insight into the type of money movement that is occurring on the transaction, whether it be retail or investments.<br>- Geolocation: Provides geographic metadata. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionsResponseBodyIncludes`](../../doc/models/transactions-response-body-includes.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userIdentifier = "user_identifier6";
String memberIdentifier = "member_identifier8";
Integer page = 1;
Integer recordsPerPage = 10;
String fromDate = "1666936800";
String toDate = "1698472800";
String fromCreatedAt = "1666936800";
String toCreatedAt = "1698472800";
String fromTimestamp = "1666936800";
String toTimestamp = "1698472800";
String fromUpdatedAt = "1666936800";
String toUpdatedAt = "1698472800";
String includes = "repeating_transactions,merchants,classifications,geolocations";

transactionsApi.listTransactionsByMemberAsync(acceptVersion, userIdentifier, memberIdentifier, page, recordsPerPage, fromDate, toDate, fromCreatedAt, toCreatedAt, fromTimestamp, toTimestamp, fromUpdatedAt, toUpdatedAt, includes).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Transactions by Tag

Use this endpoint to get a list of all transactions associated with a particular tag  according to the tag's unique GUID. This lists all transactions that have been assigned to a particular  tag using the create tagging endpoint. <br /><br />Enhanced transaction data may be requested using the  `includes` parameter. To use this optional parameter, the value should include the optional metadata  requested such as `repeating_transactions`, `merchants`, `classifications`, `geolocations`. For more  information, see the [Optional Enhancement Query Parameter guide](/api-reference/platform-api/reference/transactions-overview#enhanced-transactions#optional-enhancement-query-parameter).

```java
CompletableFuture<ApiResponse<TransactionsResponseBodyIncludes>> listTransactionsByTagAsync(
    final String acceptVersion,
    final String userIdentifier,
    final String tagGuid,
    final Integer page,
    final Integer recordsPerPage,
    final String fromDate,
    final String toDate,
    final String fromCreatedAt,
    final String toCreatedAt,
    final String fromUpdatedAt,
    final String toUpdatedAt,
    final String includes)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `tagGuid` | `String` | Template, Required | The unique id for a `tag`. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `fromDate` | `String` | Query, Optional | Filter transactions from this date. This only supports unix timestamp format. Defaults to 120 days ago if not provided. |
| `toDate` | `String` | Query, Optional | Filter transactions to this date (at midnight). This only supports unix timestamp format. Defaults to 5 days forward from the day the request is made to capture pending transactions. |
| `fromCreatedAt` | `String` | Query, Optional | Filter transactions from the date the transaction was created. This only supports unix timestamp format. |
| `toCreatedAt` | `String` | Query, Optional | Filter transaction to the date in which the transaction was created. This only supports unix timestamp format. |
| `fromUpdatedAt` | `String` | Query, Optional | Filter transactions from the date in which the transaction was updated. This only supports unix timestamp format. |
| `toUpdatedAt` | `String` | Query, Optional | Filter transactions to the date in which the transaction was updated. This only supports unix timestamp format. |
| `includes` | `String` | Query, Optional | Options for enhanced transactions. This query parameter is optional. Possible additional metadata: `repeating_transactions`, `merchants`, `classifications`, `geolocations`. The query value is format sensitive. To retrieve all available enhancements, append:<br><br>`?includes=repeating_transactions,merchants,classifications,geolocations`.<br><br>The query options may be combined to specific enhancements. For example, to request Repeating Transactions and Geolocation data, use:<br><br>`?includes=repeating_transactions,geolocations`.<br><br>- Repeating Transactions: Identifies transactions with predictable recurrence patterns (e.g., Bill, Income, Subscription).<br>- Merchants: Enriches transactions with merchant name.<br>- Classifications: Provides more insight into the type of money movement that is occurring on the transaction, whether it be retail or investments.<br>- Geolocation: Provides geographic metadata. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionsResponseBodyIncludes`](../../doc/models/transactions-response-body-includes.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userIdentifier = "user_identifier6";
String tagGuid = "TAG-aef36e72-6294-4c38-844d-e573e80aed52";
Integer page = 1;
Integer recordsPerPage = 10;
String fromDate = "1666936800";
String toDate = "1698472800";
String fromCreatedAt = "1666936800";
String toCreatedAt = "1698472800";
String fromUpdatedAt = "1666936800";
String toUpdatedAt = "1698472800";
String includes = "repeating_transactions,merchants,classifications,geolocations";

transactionsApi.listTransactionsByTagAsync(acceptVersion, userIdentifier, tagGuid, page, recordsPerPage, fromDate, toDate, fromCreatedAt, toCreatedAt, fromUpdatedAt, toUpdatedAt, includes).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Transaction Rule

Use this endpoint to permanently delete a transaction rule based on its unique GUID.

```java
CompletableFuture<ApiResponse<Void>> deleteTransactionRuleAsync(
    final String acceptVersion,
    final String transactionRuleGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `transactionRuleGuid` | `String` | Template, Required | The unique id for a `transaction_rule`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`void`

## Example Usage

```java
String acceptVersion = "v20250224";
String transactionRuleGuid = "TXR-a080e0f9-a2d4-4d6f-9e03-672cc357a4d3";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

transactionsApi.deleteTransactionRuleAsync(acceptVersion, transactionRuleGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Transactions

Requests to this endpoint return a list of transactions associated with the specified  `user`, across all members and accounts associated with that `user`. <br /><br />Enhanced transaction  data may be requested using the `includes` parameter. To use this optional parameter, the value should  include the optional metadata requested such as `repeating_transactions`, `merchants`, `classifications`,  `geolocations`. For more information, see the [Optional Enhancement Query Parameter guide](/api-reference/platform-api/reference/transactions-overview#enhanced-transactions#optional-enhancement-query-parameter).

```java
CompletableFuture<ApiResponse<TransactionsResponseBodyIncludes>> listTransactionsAsync(
    final String acceptVersion,
    final String userIdentifier,
    final Integer page,
    final Integer recordsPerPage,
    final String fromDate,
    final String toDate,
    final String fromCreatedAt,
    final String toCreatedAt,
    final String fromUpdatedAt,
    final String toUpdatedAt,
    final String useCase,
    final String includes)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `fromDate` | `String` | Query, Optional | Filter transactions from this date. This only supports unix timestamp format. Defaults to 120 days ago if not provided. |
| `toDate` | `String` | Query, Optional | Filter transactions to this date (at midnight). This only supports unix timestamp format. Defaults to 5 days forward from the day the request is made to capture pending transactions. |
| `fromCreatedAt` | `String` | Query, Optional | Filter transactions from the date the transaction was created. This only supports unix timestamp format. |
| `toCreatedAt` | `String` | Query, Optional | Filter transaction to the date in which the transaction was created. This only supports unix timestamp format. |
| `fromUpdatedAt` | `String` | Query, Optional | Filter transactions from the date in which the transaction was updated. This only supports unix timestamp format. |
| `toUpdatedAt` | `String` | Query, Optional | Filter transactions to the date in which the transaction was updated. This only supports unix timestamp format. |
| `useCase` | `String` | Query, Optional | The use case associated with the member. Valid values are `PFM` and `MONEY_MOVEMENT`. For example, you can append either `?use_case=PFM` or `?use_case=MONEY_MOVEMENT`. |
| `includes` | `String` | Query, Optional | Options for enhanced transactions. This query parameter is optional. Possible additional metadata: `repeating_transactions`, `merchants`, `classifications`, `geolocations`. The query value is format sensitive. To retrieve all available enhancements, append:<br><br>`?includes=repeating_transactions,merchants,classifications,geolocations`.<br><br>The query options may be combined to specific enhancements. For example, to request Repeating Transactions and Geolocation data, use:<br><br>`?includes=repeating_transactions,geolocations`.<br><br>- Repeating Transactions: Identifies transactions with predictable recurrence patterns (e.g., Bill, Income, Subscription).<br>- Merchants: Enriches transactions with merchant name.<br>- Classifications: Provides more insight into the type of money movement that is occurring on the transaction, whether it be retail or investments.<br>- Geolocation: Provides geographic metadata. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionsResponseBodyIncludes`](../../doc/models/transactions-response-body-includes.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userIdentifier = "user_identifier6";
Integer page = 1;
Integer recordsPerPage = 10;
String fromDate = "1666936800";
String toDate = "1698472800";
String fromCreatedAt = "1666936800";
String toCreatedAt = "1698472800";
String fromUpdatedAt = "1666936800";
String toUpdatedAt = "1698472800";
String includes = "repeating_transactions,merchants,classifications,geolocations";

transactionsApi.listTransactionsAsync(acceptVersion, userIdentifier, page, recordsPerPage, fromDate, toDate, fromCreatedAt, toCreatedAt, fromUpdatedAt, toUpdatedAt, null, includes).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Transaction

Requests to this endpoint will return the attributes of the specified `transaction`. To  read a manual transaction, use the manual transaction guid in the path as the `transactionGuid`. <br /><br /> Enhanced transaction data may be requested using the `includes` parameter. To use this optional parameter,  the value should include the optional metadata requested such as `repeating_transactions`, `merchants`,  `classifications`, `geolocations`. For more information, see the [Optional Enhancement Query Parameter guide](/api-reference/platform-api/reference/transactions-overview#enhanced-transactions#optional-enhancement-query-parameter).

```java
CompletableFuture<ApiResponse<TransactionsResponseBodyIncludes>> readTransactionAsync(
    final String userGuid,
    final String transactionGuid,
    final String acceptVersion,
    final String includes)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `transactionGuid` | `String` | Template, Required | The unique id for a `transaction`. |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `includes` | `String` | Query, Optional | Options for enhanced transactions. This query parameter is optional. Possible additional metadata: `repeating_transactions`, `merchants`, `classifications`, `geolocations`. The query value is format sensitive. To retrieve all available enhancements, append:<br><br>`?includes=repeating_transactions,merchants,classifications,geolocations`.<br><br>The query options may be combined to specific enhancements. For example, to request Repeating Transactions and Geolocation data, use:<br><br>`?includes=repeating_transactions,geolocations`.<br><br>- Repeating Transactions: Identifies transactions with predictable recurrence patterns (e.g., Bill, Income, Subscription).<br>- Merchants: Enriches transactions with merchant name.<br>- Classifications: Provides more insight into the type of money movement that is occurring on the transaction, whether it be retail or investments.<br>- Geolocation: Provides geographic metadata. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionsResponseBodyIncludes`](../../doc/models/transactions-response-body-includes.md).

## Example Usage

```java
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String transactionGuid = "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4";
String acceptVersion = "v20250224";
String includes = "repeating_transactions,merchants,classifications,geolocations";

transactionsApi.readTransactionAsync(userGuid, transactionGuid, acceptVersion, includes).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Transaction

Use this endpoint to update the `description` of a specific transaction according to its unique GUID.

```java
CompletableFuture<ApiResponse<TransactionResponseBody>> updateTransactionAsync(
    final String userGuid,
    final String transactionGuid,
    final String acceptVersion,
    final TransactionUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `transactionGuid` | `String` | Template, Required | The unique id for a `transaction`. |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `body` | [`TransactionUpdateRequestBody`](../../doc/models/transaction-update-request-body.md) | Body, Required | Transaction object to be updated with a new description |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionResponseBody`](../../doc/models/transaction-response-body.md).

## Example Usage

```java
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String transactionGuid = "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4";
String acceptVersion = "v20250224";
TransactionUpdateRequestBody body = new TransactionUpdateRequestBody.Builder()
    .build();

transactionsApi.updateTransactionAsync(userGuid, transactionGuid, acceptVersion, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Manual Transactions

Delete a manual transaction. In the path, use the manual transaction guid as the `transaction_guid`, such as `MAN-810828b0-5210-4878-9bd3-f4ce514f90c4`.

```java
CompletableFuture<ApiResponse<Void>> deleteManualTransactionsAsync(
    final String userGuid,
    final String transactionGuid,
    final String acceptVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `transactionGuid` | `String` | Template, Required | The unique id for a `transaction`. |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |

## Response Type

`void`

## Example Usage

```java
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String transactionGuid = "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4";
String acceptVersion = "v20250224";

transactionsApi.deleteManualTransactionsAsync(userGuid, transactionGuid, acceptVersion).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Transaction by Account

Requests to this endpoint will return the attributes of the specified `transaction`. To  read a manual transaction, use the manual transaction guid in the path as the `transactionGuid`. <br /><br /> Enhanced transaction data may be requested using the `includes` parameter. To use this optional parameter,  the value should include the optional metadata requested such as `repeating_transactions`, `merchants`,  `classifications`, `geolocations`. For more information, see the [Optional Enhancement Query Parameter guide](/api-reference/platform-api/reference/transactions-overview#enhanced-transactions#optional-enhancement-query-parameter).

```java
CompletableFuture<ApiResponse<TransactionsResponseBodyIncludes>> readTransactionByAccountAsync(
    final String userIdentifier,
    final String memberIdentifier,
    final String accountIdentifier,
    final String transactionIdentifier,
    final String acceptVersion,
    final String includes)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `String` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `accountIdentifier` | `String` | Template, Required | Use either the account `id` you defined or the MX-defined account `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `transactionIdentifier` | `String` | Template, Required | Use either the transaction `id` you defined or the MX-defined transaction `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `includes` | `String` | Query, Optional | Options for enhanced transactions. This query parameter is optional. Possible additional metadata: `repeating_transactions`, `merchants`, `classifications`, `geolocations`. The query value is format sensitive. To retrieve all available enhancements, append:<br><br>`?includes=repeating_transactions,merchants,classifications,geolocations`.<br><br>The query options may be combined to specific enhancements. For example, to request Repeating Transactions and Geolocation data, use:<br><br>`?includes=repeating_transactions,geolocations`.<br><br>- Repeating Transactions: Identifies transactions with predictable recurrence patterns (e.g., Bill, Income, Subscription).<br>- Merchants: Enriches transactions with merchant name.<br>- Classifications: Provides more insight into the type of money movement that is occurring on the transaction, whether it be retail or investments.<br>- Geolocation: Provides geographic metadata. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionsResponseBodyIncludes`](../../doc/models/transactions-response-body-includes.md).

## Example Usage

```java
String userIdentifier = "user_identifier6";
String memberIdentifier = "member_identifier8";
String accountIdentifier = "account_identifier0";
String transactionIdentifier = "transaction_identifier0";
String acceptVersion = "v20250224";
String includes = "repeating_transactions,merchants,classifications,geolocations";

transactionsApi.readTransactionByAccountAsync(userIdentifier, memberIdentifier, accountIdentifier, transactionIdentifier, acceptVersion, includes).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Transaction by Account

Use this endpoint to update the `description` of a specific transaction according to its unique GUID.

```java
CompletableFuture<ApiResponse<TransactionResponseBody>> updateTransactionByAccountAsync(
    final String userIdentifier,
    final String memberIdentifier,
    final String accountIdentifier,
    final String transactionIdentifier,
    final String acceptVersion,
    final TransactionUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `String` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `accountIdentifier` | `String` | Template, Required | Use either the account `id` you defined or the MX-defined account `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `transactionIdentifier` | `String` | Template, Required | Use either the transaction `id` you defined or the MX-defined transaction `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `body` | [`TransactionUpdateRequestBody`](../../doc/models/transaction-update-request-body.md) | Body, Required | Transaction object to be updated with a new description |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionResponseBody`](../../doc/models/transaction-response-body.md).

## Example Usage

```java
String userIdentifier = "user_identifier6";
String memberIdentifier = "member_identifier8";
String accountIdentifier = "account_identifier0";
String transactionIdentifier = "transaction_identifier0";
String acceptVersion = "v20250224";
TransactionUpdateRequestBody body = new TransactionUpdateRequestBody.Builder()
    .build();

transactionsApi.updateTransactionByAccountAsync(userIdentifier, memberIdentifier, accountIdentifier, transactionIdentifier, acceptVersion, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Repeating Transactions

Retrieve a list of all recurring transactions for a user. <br /><br />For more see the [Repeating Transactions guide](/api-reference/platform-api/reference/transactions-overview#repeating-transactions).

```java
CompletableFuture<ApiResponse<RepeatingTransactionsResponseBody>> repeatingTransactionsAsync(
    final String acceptVersion,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`RepeatingTransactionsResponseBody`](../../doc/models/repeating-transactions-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

transactionsApi.repeatingTransactionsAsync(acceptVersion, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Specific Repeating Transaction

Get a Specific Repeating Transaction.

```java
CompletableFuture<ApiResponse<RepeatingTransactionsResponseBody>> specificRepeatingTransactionAsync(
    final String acceptVersion,
    final String userGuid,
    final String repeatingTransactionGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `repeatingTransactionGuid` | `String` | Template, Required | The unique id for a recurring transaction. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`RepeatingTransactionsResponseBody`](../../doc/models/repeating-transactions-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String repeatingTransactionGuid = "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4";

transactionsApi.specificRepeatingTransactionAsync(acceptVersion, userGuid, repeatingTransactionGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Split Transactions

This endpoint deletes all split transactions linked to a parent transaction, but it leaves the parent transaction active. This request will also update the parent transaction's has_been_split field to false. This endpoint accepts the optional MX-Skip-Webhook header.

```java
CompletableFuture<ApiResponse<Void>> deleteSplitTransactionsAsync(
    final String transactionGuid,
    final String userGuid,
    final String acceptVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transactionGuid` | `String` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |

## Response Type

`void`

## Example Usage

```java
String transactionGuid = "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String acceptVersion = "v20250224";

transactionsApi.deleteSplitTransactionsAsync(transactionGuid, userGuid, acceptVersion).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Split Transactions

This endpoint creates two or more child transactions that are branched from a previous transaction. This endpoint allows you to link multiple categories, descriptions, and amounts to a parent transaction.  When a split transaction is created, the parent transaction's `has_been_split` field will automatically be updated to true and the child transactions' `parent_guid` will have the transaction guid of the parent. The total amount of the child transactions must equal the amount of the parent transaction. Once a transaction has been split it can't be split again.    In order to re-split a transaction, it must first be un-split. This can be done by calling the Delete Split Transactions endpoint. Calling this endpoint will delete the existing child transactions and update the parent transaction's `has_been_split` field to false. You can then re-split the parent transaction by calling Create Split Transaction again.

```java
CompletableFuture<ApiResponse<SplitTransactionsResponseBody>> createSplitTransactionsAsync(
    final String transactionGuid,
    final String userGuid,
    final String acceptVersion,
    final SplitTransactionRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transactionGuid` | `String` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `body` | [`SplitTransactionRequestBody`](../../doc/models/split-transaction-request-body.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SplitTransactionsResponseBody`](../../doc/models/split-transactions-response-body.md).

## Example Usage

```java
String transactionGuid = "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String acceptVersion = "v20250224";
SplitTransactionRequestBody body = new SplitTransactionRequestBody.Builder(
    new SplitTransactionRequest.Builder(
        61.11D
    )
    .description("Chevron Gas")
    .categoryGuid("CAT-b6d61a19-30a7-e852-2703-bdfb4072289e")
    .memo("Chips and Soda")
    .build()
)
.build();

transactionsApi.createSplitTransactionsAsync(transactionGuid, userGuid, acceptVersion, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Split Transactionsby Account

This endpoint deletes all split transactions linked to a parent transaction, but it leaves the parent transaction active. This request will also update the parent transaction's has_been_split field to false. This endpoint accepts the optional MX-Skip-Webhook header.

```java
CompletableFuture<ApiResponse<Void>> deleteSplitTransactionsbyAccountAsync(
    final String userIdentifier,
    final String memberIdentifier,
    final String accountIdentifier,
    final String transactionIdentifier,
    final String acceptVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `String` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `accountIdentifier` | `String` | Template, Required | Use either the account `id` you defined or the MX-defined account `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `transactionIdentifier` | `String` | Template, Required | Use either the transaction `id` you defined or the MX-defined transaction `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |

## Response Type

`void`

## Example Usage

```java
String userIdentifier = "user_identifier6";
String memberIdentifier = "member_identifier8";
String accountIdentifier = "account_identifier0";
String transactionIdentifier = "transaction_identifier0";
String acceptVersion = "v20250224";

transactionsApi.deleteSplitTransactionsbyAccountAsync(userIdentifier, memberIdentifier, accountIdentifier, transactionIdentifier, acceptVersion).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Split Transactionsby Account

This endpoint creates two or more child transactions that are branched from a previous transaction. This endpoint allows you to link multiple categories, descriptions, and amounts to a parent transaction.  When a split transaction is created, the parent transaction's `has_been_split` field will automatically be updated to true and the child transactions' `parent_guid` will have the transaction guid of the parent. The total amount of the child transactions must equal the amount of the parent transaction. Once a transaction has been split it can't be split again.    In order to re-split a transaction, it must first be un-split. This can be done by calling the Delete Split Transactions endpoint. Calling this endpoint will delete the existing child transactions and update the parent transaction's `has_been_split` field to false. You can then re-split the parent transaction by calling Create Split Transaction again.

```java
CompletableFuture<ApiResponse<SplitTransactionsResponseBody>> createSplitTransactionsbyAccountAsync(
    final String userIdentifier,
    final String memberIdentifier,
    final String accountIdentifier,
    final String transactionIdentifier,
    final String acceptVersion,
    final SplitTransactionRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `String` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `accountIdentifier` | `String` | Template, Required | Use either the account `id` you defined or the MX-defined account `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `transactionIdentifier` | `String` | Template, Required | Use either the transaction `id` you defined or the MX-defined transaction `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `body` | [`SplitTransactionRequestBody`](../../doc/models/split-transaction-request-body.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SplitTransactionsResponseBody`](../../doc/models/split-transactions-response-body.md).

## Example Usage

```java
String userIdentifier = "user_identifier6";
String memberIdentifier = "member_identifier8";
String accountIdentifier = "account_identifier0";
String transactionIdentifier = "transaction_identifier0";
String acceptVersion = "v20250224";
SplitTransactionRequestBody body = new SplitTransactionRequestBody.Builder(
    new SplitTransactionRequest.Builder(
        61.11D
    )
    .description("Chevron Gas")
    .categoryGuid("CAT-b6d61a19-30a7-e852-2703-bdfb4072289e")
    .memo("Chips and Soda")
    .build()
)
.build();

transactionsApi.createSplitTransactionsbyAccountAsync(userIdentifier, memberIdentifier, accountIdentifier, transactionIdentifier, acceptVersion, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

