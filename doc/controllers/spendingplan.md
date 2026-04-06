# Spendingplan

```java
SpendingplanApi spendingplanApi = client.getSpendingplanApi();
```

## Class Name

`SpendingplanApi`

## Methods

* [Create Spending Plan Iteration Item](../../doc/controllers/spendingplan.md#create-spending-plan-iteration-item)
* [List Spending Plan Iteration Items](../../doc/controllers/spendingplan.md#list-spending-plan-iteration-items)
* [Create Spending Plan](../../doc/controllers/spendingplan.md#create-spending-plan)
* [List Spending Plans](../../doc/controllers/spendingplan.md#list-spending-plans)
* [Delete Spending Plan Account](../../doc/controllers/spendingplan.md#delete-spending-plan-account)
* [Read Spending Plan Account](../../doc/controllers/spendingplan.md#read-spending-plan-account)
* [Delete Spending Plan Iteration Item](../../doc/controllers/spendingplan.md#delete-spending-plan-iteration-item)
* [Read Spending Plan Iteration Item](../../doc/controllers/spendingplan.md#read-spending-plan-iteration-item)
* [Update Spending Plan Iteration Item](../../doc/controllers/spendingplan.md#update-spending-plan-iteration-item)
* [Delete Spending Plan](../../doc/controllers/spendingplan.md#delete-spending-plan)
* [Read Spending Plan User](../../doc/controllers/spendingplan.md#read-spending-plan-user)
* [List Spending Plan Accounts](../../doc/controllers/spendingplan.md#list-spending-plan-accounts)
* [List Spending Plan Iterations](../../doc/controllers/spendingplan.md#list-spending-plan-iterations)
* [Read Current Spending Plan Iteration](../../doc/controllers/spendingplan.md#read-current-spending-plan-iteration)
* [Read Spending Plan Iteration](../../doc/controllers/spendingplan.md#read-spending-plan-iteration)


# Create Spending Plan Iteration Item

This endpoint creates a new `spending_plan_iteration_item`.

```java
CompletableFuture<ApiResponse<SpendingPlanIterationItemResponse>> createSpendingPlanIterationItemAsync(
    final String acceptVersion,
    final String spendingPlanGuid,
    final String userGuid,
    final SpendingPlanIterationItemCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `spendingPlanGuid` | `String` | Template, Required | The unique ID for the `spending_plan`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`SpendingPlanIterationItemCreateRequestBody`](../../doc/models/spending-plan-iteration-item-create-request-body.md) | Body, Required | Iteration item to be created with required parameter (planned_amount) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SpendingPlanIterationItemResponse`](../../doc/models/spending-plan-iteration-item-response.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
SpendingPlanIterationItemCreateRequestBody body = new SpendingPlanIterationItemCreateRequestBody.Builder(
    61.11D
)
.categoryGuid("CAT-b6d61a19-30a7-e852-2703-bdfb4072289e")
.itemType(1D)
.scheduledPaymentGuid("SCP-c731988a-712f-4f83-9b3b-0aa5b3d5208b")
.topLevelCategoryGuid("CAT-9588eaad-90a4-bb5c-66c8-1812503d0db8")
.build();

spendingplanApi.createSpendingPlanIterationItemAsync(acceptVersion, spendingPlanGuid, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Spending Plan Iteration Items

Use this endpoint to list all the spending plan `iteration_items` associated with the `iteration`.

```java
CompletableFuture<ApiResponse<SpendingPlanIterationItemsResponseBody>> listSpendingPlanIterationItemsAsync(
    final String acceptVersion,
    final String userGuid,
    final String spendingPlanGuid,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `String` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SpendingPlanIterationItemsResponseBody`](../../doc/models/spending-plan-iteration-items-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
Integer page = 1;
Integer recordsPerPage = 10;

spendingplanApi.listSpendingPlanIterationItemsAsync(acceptVersion, userGuid, spendingPlanGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Spending Plan

This endpoint creates a new `spending_plan` for the user.

```java
CompletableFuture<ApiResponse<SpendingPlanResponse>> createSpendingPlanAsync(
    final String acceptVersion,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SpendingPlanResponse`](../../doc/models/spending-plan-response.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

spendingplanApi.createSpendingPlanAsync(acceptVersion, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Spending Plans

Use this endpoint to list all the spending plans associated with the user.

```java
CompletableFuture<ApiResponse<SpendingPlansResponseBody>> listSpendingPlansAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SpendingPlansResponseBody`](../../doc/models/spending-plans-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

spendingplanApi.listSpendingPlansAsync(acceptVersion, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Spending Plan Account

Use this endpoint to delete a `spending_plan_account`.

```java
CompletableFuture<ApiResponse<Void>> deleteSpendingPlanAccountAsync(
    final String acceptVersion,
    final String userGuid,
    final String spendingPlanGuid,
    final String spendingPlanAccountGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `String` | Template, Required | The unique ID for the `spending_plan`. |
| `spendingPlanAccountGuid` | `String` | Template, Required | The unique ID for the specified account. |

## Response Type

`void`

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
String spendingPlanAccountGuid = "ACT-e9f80fee-84da-7s7r-9a5e-0346g4279b4c";

spendingplanApi.deleteSpendingPlanAccountAsync(acceptVersion, userGuid, spendingPlanGuid, spendingPlanAccountGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Spending Plan Account

Use this endpoint to read the attributes of a specific spending plan account according to its unique GUID.

```java
CompletableFuture<ApiResponse<SpendingPlanAccountResponse>> readSpendingPlanAccountAsync(
    final String acceptVersion,
    final String userGuid,
    final String spendingPlanGuid,
    final String spendingPlanAccountGuid,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `String` | Template, Required | The unique ID for the `spending_plan`. |
| `spendingPlanAccountGuid` | `String` | Template, Required | The unique ID for the specified account. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SpendingPlanAccountResponse`](../../doc/models/spending-plan-account-response.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
String spendingPlanAccountGuid = "ACT-e9f80fee-84da-7s7r-9a5e-0346g4279b4c";
Integer page = 1;
Integer recordsPerPage = 10;

spendingplanApi.readSpendingPlanAccountAsync(acceptVersion, userGuid, spendingPlanGuid, spendingPlanAccountGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Spending Plan Iteration Item

Use this endpoint to delete a spending plan `iteration_item`.

```java
CompletableFuture<ApiResponse<Void>> deleteSpendingPlanIterationItemAsync(
    final String acceptVersion,
    final String userGuid,
    final String spendingPlanGuid,
    final String iterationItemGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `String` | Template, Required | The unique ID for the `spending_plan`. |
| `iterationItemGuid` | `String` | Template, Required | The unique ID for the `iteration_item`. |

## Response Type

`void`

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
String iterationItemGuid = "SII-a4dc1549-da28-1245-9c9c-53eee4cdfbe3";

spendingplanApi.deleteSpendingPlanIterationItemAsync(acceptVersion, userGuid, spendingPlanGuid, iterationItemGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Spending Plan Iteration Item

Use this endpoint to read the attributes of a specific spending plan `iteration_item` according to its unique GUID.

```java
CompletableFuture<ApiResponse<SpendingPlanIterationItemResponse>> readSpendingPlanIterationItemAsync(
    final String acceptVersion,
    final String userGuid,
    final String spendingPlanGuid,
    final String iterationItemGuid,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `String` | Template, Required | The unique ID for the `spending_plan`. |
| `iterationItemGuid` | `String` | Template, Required | The unique ID for the `iteration_item`. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SpendingPlanIterationItemResponse`](../../doc/models/spending-plan-iteration-item-response.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
String iterationItemGuid = "SII-a4dc1549-da28-1245-9c9c-53eee4cdfbe3";
Integer page = 1;
Integer recordsPerPage = 10;

spendingplanApi.readSpendingPlanIterationItemAsync(acceptVersion, userGuid, spendingPlanGuid, iterationItemGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Spending Plan Iteration Item

Use this endpoint to update an existing `spending_plan_iteration_item`.

```java
CompletableFuture<ApiResponse<SpendingPlanIterationItemResponse>> updateSpendingPlanIterationItemAsync(
    final String acceptVersion,
    final String userGuid,
    final String spendingPlanGuid,
    final String iterationItemGuid,
    final SpendingPlanIterationItemCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `String` | Template, Required | The unique ID for the `spending_plan`. |
| `iterationItemGuid` | `String` | Template, Required | The unique ID for the `iteration_item`. |
| `body` | [`SpendingPlanIterationItemCreateRequestBody`](../../doc/models/spending-plan-iteration-item-create-request-body.md) | Body, Required | Iteration item to be updated with required parameter (planned_amount) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SpendingPlanIterationItemResponse`](../../doc/models/spending-plan-iteration-item-response.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
String iterationItemGuid = "SII-a4dc1549-da28-1245-9c9c-53eee4cdfbe3";
SpendingPlanIterationItemCreateRequestBody body = new SpendingPlanIterationItemCreateRequestBody.Builder(
    61.11D
)
.categoryGuid("CAT-b6d61a19-30a7-e852-2703-bdfb4072289e")
.itemType(1D)
.scheduledPaymentGuid("SCP-c731988a-712f-4f83-9b3b-0aa5b3d5208b")
.topLevelCategoryGuid("CAT-9588eaad-90a4-bb5c-66c8-1812503d0db8")
.build();

spendingplanApi.updateSpendingPlanIterationItemAsync(acceptVersion, userGuid, spendingPlanGuid, iterationItemGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Spending Plan

Use this endpoint to delete a user's `spending_plan`.

```java
CompletableFuture<ApiResponse<Void>> deleteSpendingPlanAsync(
    final String acceptVersion,
    final String userGuid,
    final String spendingPlanGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `String` | Template, Required | The unique ID for the `spending_plan`. |

## Response Type

`void`

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";

spendingplanApi.deleteSpendingPlanAsync(acceptVersion, userGuid, spendingPlanGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Spending Plan User

Use this endpoint to read the attributes of a specific spending plan according to its unique GUID.

```java
CompletableFuture<ApiResponse<SpendingPlanResponse>> readSpendingPlanUserAsync(
    final String acceptVersion,
    final String userGuid,
    final String spendingPlanGuid,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `String` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SpendingPlanResponse`](../../doc/models/spending-plan-response.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
Integer page = 1;
Integer recordsPerPage = 10;

spendingplanApi.readSpendingPlanUserAsync(acceptVersion, userGuid, spendingPlanGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Spending Plan Accounts

Use this endpoint to list all the spending plan accounts associated with the spending plan.

```java
CompletableFuture<ApiResponse<SpendingPlanAccountsResponse>> listSpendingPlanAccountsAsync(
    final String acceptVersion,
    final String userGuid,
    final String spendingPlanGuid,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `String` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SpendingPlanAccountsResponse`](../../doc/models/spending-plan-accounts-response.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
Integer page = 1;
Integer recordsPerPage = 10;

spendingplanApi.listSpendingPlanAccountsAsync(acceptVersion, userGuid, spendingPlanGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Spending Plan Iterations

Use this endpoint to list all the spending plan `iterations` associated with the `spending_plan`.

```java
CompletableFuture<ApiResponse<SpendingPlanIterationsResponse>> listSpendingPlanIterationsAsync(
    final String acceptVersion,
    final String userGuid,
    final String spendingPlanGuid,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `String` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SpendingPlanIterationsResponse`](../../doc/models/spending-plan-iterations-response.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
Integer page = 1;
Integer recordsPerPage = 10;

spendingplanApi.listSpendingPlanIterationsAsync(acceptVersion, userGuid, spendingPlanGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Current Spending Plan Iteration

Use this endpoint to read the attributes of the current spending plan `iteration`.

```java
CompletableFuture<ApiResponse<SpendingPlanIterationResponse>> readCurrentSpendingPlanIterationAsync(
    final String acceptVersion,
    final String userGuid,
    final String spendingPlanGuid,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `String` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SpendingPlanIterationResponse`](../../doc/models/spending-plan-iteration-response.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
Integer page = 1;
Integer recordsPerPage = 10;

spendingplanApi.readCurrentSpendingPlanIterationAsync(acceptVersion, userGuid, spendingPlanGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Spending Plan Iteration

Use this endpoint to read the attributes of a specific spending plan `iteration` according to its `iteration_number`.

```java
CompletableFuture<ApiResponse<SpendingPlanIterationResponse>> readSpendingPlanIterationAsync(
    final String acceptVersion,
    final String userGuid,
    final String spendingPlanGuid,
    final int iterationNumber,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `String` | Template, Required | The unique ID for the `spending_plan`. |
| `iterationNumber` | `int` | Template, Required | The current iteration number for the spending plan `iteration`. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SpendingPlanIterationResponse`](../../doc/models/spending-plan-iteration-response.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String spendingPlanGuid = "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262";
int iterationNumber = 1;
Integer page = 1;
Integer recordsPerPage = 10;

spendingplanApi.readSpendingPlanIterationAsync(acceptVersion, userGuid, spendingPlanGuid, iterationNumber, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

