# Budgets

Use these endpoints to create and manage budgets for your end users.

You can create a budget for a specific category or autogenerate a budget for several categories based on existing transactions.

Each budget has a `category_guid`, relating to one of the [categories](docs.mx.com/api-reference/platform-api/reference/categories#default-categories-and-subcategories).

```java
BudgetsApi budgetsApi = client.getBudgetsApi();
```

## Class Name

`BudgetsApi`

## Methods

* [Auto Generate Budgets](../../doc/controllers/budgets.md#auto-generate-budgets)
* [Create Budget](../../doc/controllers/budgets.md#create-budget)
* [List All Budgets](../../doc/controllers/budgets.md#list-all-budgets)
* [Read Specific Budget](../../doc/controllers/budgets.md#read-specific-budget)
* [Update Specific Budget](../../doc/controllers/budgets.md#update-specific-budget)
* [Delete Budget](../../doc/controllers/budgets.md#delete-budget)


# Auto Generate Budgets

This endpoint will automatically create budgets for several categories based on existing transactions; these budgets are returned as an array. Specifically, budgets will only be generated if the `user` has at least one `transaction` in a given category during each of the two previous calendar months. For example, if the request is made on March 6, and there is at least one "Bills & Utilities" `transaction` in both January and February, a budget will be generated for "Bills & Utilities." If there are two "Bills & Utilities" transactions in February but none in January, no budget will be generated for that category. If budgets already exist for particular categories, new budgets will be generated and returned based on the available transactions. If one or more budgets remain unchanged, they will nevertheless be returned in the response. If no transaction data for the `user` meet the above criteria, a `422 Unprocessable Entity` error will be returned with status code 4221 along with the message, `There aren't enough transactions to automatically create any budgets`.

```java
CompletableFuture<ApiResponse<BudgetResponseBody>> autoGenerateBudgetsAsync(
    final String acceptVersion,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`BudgetResponseBody`](../../doc/models/budget-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

budgetsApi.autoGenerateBudgetsAsync(acceptVersion, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Budget

Create a budget. This endpoint accepts the optional `MX-Skip-Webhook` header and `skip_webhook` parameter. You cannot create a duplicate budget. For example, if you attempt to create a budget for "Gas", but that budget already exist, the request will fail. You can retrieve a list of all existing categories by using the List Categories endpoint.

```java
CompletableFuture<ApiResponse<BudgetResponseBody>> createBudgetAsync(
    final String acceptVersion,
    final String userGuid,
    final BudgetCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`BudgetCreateRequestBody`](../../doc/models/budget-create-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`BudgetResponseBody`](../../doc/models/budget-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
BudgetCreateRequestBody body = new BudgetCreateRequestBody.Builder()
    .build();

budgetsApi.createBudgetAsync(acceptVersion, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List All Budgets

List all budgets

```java
CompletableFuture<ApiResponse<BudgetResponseBody>> listAllBudgetsAsync(
    final String acceptVersion,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`BudgetResponseBody`](../../doc/models/budget-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

budgetsApi.listAllBudgetsAsync(acceptVersion, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Specific Budget

Read a specific budget.

```java
CompletableFuture<ApiResponse<BudgetResponseBody>> readSpecificBudgetAsync(
    final String acceptVersion,
    final String userGuid,
    final String budgetGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `budgetGuid` | `String` | Template, Required | The unique identifier for the budget. Defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`BudgetResponseBody`](../../doc/models/budget-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String budgetGuid = "budget_guid6";

budgetsApi.readSpecificBudgetAsync(acceptVersion, userGuid, budgetGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Specific Budget

Update a specific budget.

```java
CompletableFuture<ApiResponse<BudgetResponseBody>> updateSpecificBudgetAsync(
    final String acceptVersion,
    final String userGuid,
    final String budgetGuid,
    final BudgetUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `budgetGuid` | `String` | Template, Required | The unique identifier for the budget. Defined by MX. |
| `body` | [`BudgetUpdateRequestBody`](../../doc/models/budget-update-request-body.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`BudgetResponseBody`](../../doc/models/budget-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String budgetGuid = "budget_guid6";
budgetsApi.updateSpecificBudgetAsync(acceptVersion, userGuid, budgetGuid, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Budget

Delete a budget.

```java
CompletableFuture<ApiResponse<Void>> deleteBudgetAsync(
    final String acceptVersion,
    final String userGuid,
    final String budgetGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `budgetGuid` | `String` | Template, Required | The unique identifier for the budget. Defined by MX. |

## Response Type

`void`

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String budgetGuid = "budget_guid6";

budgetsApi.deleteBudgetAsync(acceptVersion, userGuid, budgetGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

