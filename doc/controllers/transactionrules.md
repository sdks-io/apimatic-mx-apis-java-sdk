# Transactionrules

```java
TransactionrulesApi transactionrulesApi = client.getTransactionrulesApi();
```

## Class Name

`TransactionrulesApi`

## Methods

* [List Transaction Rules](../../doc/controllers/transactionrules.md#list-transaction-rules)
* [Create Transaction Rule](../../doc/controllers/transactionrules.md#create-transaction-rule)
* [Read Transaction Rule](../../doc/controllers/transactionrules.md#read-transaction-rule)
* [Update Transaction Rule](../../doc/controllers/transactionrules.md#update-transaction-rule)


# List Transaction Rules

Use this endpoint to read the attributes of all existing transaction rules belonging to the user.

```java
CompletableFuture<ApiResponse<TransactionRulesResponseBody>> listTransactionRulesAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionRulesResponseBody`](../../doc/models/transaction-rules-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

transactionrulesApi.listTransactionRulesAsync(acceptVersion, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Transaction Rule

Use this endpoint to create a new transaction rule. The newly-created `transaction_rule` object will be returned if successful.

For more information about transaction rules, see the [Transaction Rules Guide](/products/experience/pfm/integration-guides/personalization/transaction-rules).

```java
CompletableFuture<ApiResponse<TransactionRuleResponseBody>> createTransactionRuleAsync(
    final String acceptVersion,
    final String userGuid,
    final TransactionRuleCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TransactionRuleCreateRequestBody`](../../doc/models/transaction-rule-create-request-body.md) | Body, Required | TransactionRule object to be created with optional parameters (description) and required parameters (category_guid and match_description) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionRuleResponseBody`](../../doc/models/transaction-rule-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
TransactionRuleCreateRequestBody body = new TransactionRuleCreateRequestBody.Builder()
    .build();

transactionrulesApi.createTransactionRuleAsync(acceptVersion, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Transaction Rule

Use this endpoint to read the attributes of an existing transaction rule based on the rule’s unique GUID.

```java
CompletableFuture<ApiResponse<TransactionRuleResponseBody>> readTransactionRuleAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionRuleResponseBody`](../../doc/models/transaction-rule-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String transactionRuleGuid = "TXR-a080e0f9-a2d4-4d6f-9e03-672cc357a4d3";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

transactionrulesApi.readTransactionRuleAsync(acceptVersion, transactionRuleGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Transaction Rule

Use this endpoint to update the attributes of a specific transaction rule based on its unique GUID. The API will respond with the updated transaction_rule object. Any attributes not provided will be left unchanged.

For more information about transaction rules, see the [Transaction Rules Guide](/products/experience/pfm/integration-guides/personalization/transaction-rules).

```java
CompletableFuture<ApiResponse<TransactionRuleResponseBody>> updateTransactionRuleAsync(
    final String acceptVersion,
    final String transactionRuleGuid,
    final String userGuid,
    final TransactionRuleUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `transactionRuleGuid` | `String` | Template, Required | The unique id for a `transaction_rule`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TransactionRuleUpdateRequestBody`](../../doc/models/transaction-rule-update-request-body.md) | Body, Required | TransactionRule object to be updated |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionRuleResponseBody`](../../doc/models/transaction-rule-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String transactionRuleGuid = "TXR-a080e0f9-a2d4-4d6f-9e03-672cc357a4d3";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
TransactionRuleUpdateRequestBody body = new TransactionRuleUpdateRequestBody.Builder()
    .build();

transactionrulesApi.updateTransactionRuleAsync(acceptVersion, transactionRuleGuid, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

