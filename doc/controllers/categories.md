# Categories

A `transaction` can have its `category` set to one of MX’s default categories or a custom category for a specific `user`.

See [Default Categories and Subcategories](docs.mx.com/api-reference/platform-api/reference/categories#default-categories-and-subcategories) for a complete list.

```java
CategoriesApi categoriesApi = client.getCategoriesApi();
```

## Class Name

`CategoriesApi`

## Methods

* [List Default Categories](../../doc/controllers/categories.md#list-default-categories)
* [Read Default Category](../../doc/controllers/categories.md#read-default-category)
* [List Date Range Category Totals by Account](../../doc/controllers/categories.md#list-date-range-category-totals-by-account)
* [List Category Totals by User](../../doc/controllers/categories.md#list-category-totals-by-user)
* [List Categories](../../doc/controllers/categories.md#list-categories)
* [Create Category](../../doc/controllers/categories.md#create-category)
* [List Default Categories by User](../../doc/controllers/categories.md#list-default-categories-by-user)
* [Delete Category](../../doc/controllers/categories.md#delete-category)
* [Read Category](../../doc/controllers/categories.md#read-category)
* [Update Category](../../doc/controllers/categories.md#update-category)


# List Default Categories

Use this endpoint to retrieve a list of all the default categories and subcategories offered within the MX Platform API. In other words, each item in the returned list will have its `is_default` field set to `true`. There are currently 119 default categories and subcategories. Both the _list default categories_ and _list default categories by user_ endpoints return the same results. The different routes are provided for convenience.

```java
CompletableFuture<ApiResponse<CategoriesResponseBody>> listDefaultCategoriesAsync(
    final String acceptVersion,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CategoriesResponseBody`](../../doc/models/categories-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
Integer page = 1;
Integer recordsPerPage = 10;

categoriesApi.listDefaultCategoriesAsync(acceptVersion, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Default Category

Use this endpoint to read the attributes of a default category.

```java
CompletableFuture<ApiResponse<CategoryResponseBody>> readDefaultCategoryAsync(
    final String acceptVersion,
    final String categoryGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `categoryGuid` | `String` | Template, Required | The unique id for a `category`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CategoryResponseBody`](../../doc/models/category-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String categoryGuid = "CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874";

categoriesApi.readDefaultCategoryAsync(acceptVersion, categoryGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Date Range Category Totals by Account

Returns a list of categories that have transactions dated within the provided date range, and the total of all transactions that belong to each category.

```java
CompletableFuture<ApiResponse<DateRangeCategoryTotalsResponseBody>> listDateRangeCategoryTotalsByAccountAsync(
    final String acceptVersion,
    final String userGuid,
    final String accountGuid,
    final String fromDate,
    final String toDate)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `accountGuid` | `String` | Template, Required | The unique id for an `account`. |
| `fromDate` | `String` | Query, Required | Filter transactions from this date. This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 120 days ago if not provided. |
| `toDate` | `String` | Query, Required | Filter transactions to this date (at midnight). This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 5 days forward from the day the request is made to capture pending transactions. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`DateRangeCategoryTotalsResponseBody`](../../doc/models/date-range-category-totals-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
String fromDate = "2024-02-01";
String toDate = "2024-08-28";

categoriesApi.listDateRangeCategoryTotalsByAccountAsync(acceptVersion, userGuid, accountGuid, fromDate, toDate).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Category Totals by User

Returns a list of categories that have transactions dated within the provided date range, and the total of all transactions that belong to each category.

```java
CompletableFuture<ApiResponse<DateRangeCategoryTotalsResponseBody>> listCategoryTotalsByUserAsync(
    final String acceptVersion,
    final String userGuid,
    final String fromDate,
    final String toDate)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `fromDate` | `String` | Query, Required | Filter transactions from this date. This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 120 days ago if not provided. |
| `toDate` | `String` | Query, Required | Filter transactions to this date (at midnight). This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 5 days forward from the day the request is made to capture pending transactions. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`DateRangeCategoryTotalsResponseBody`](../../doc/models/date-range-category-totals-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String fromDate = "2024-02-01";
String toDate = "2024-08-28";

categoriesApi.listCategoryTotalsByUserAsync(acceptVersion, userGuid, fromDate, toDate).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Categories

Use this endpoint to list all categories associated with a `user`, including both default and custom categories.

```java
CompletableFuture<ApiResponse<CategoriesResponseBody>> listCategoriesAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CategoriesResponseBody`](../../doc/models/categories-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

categoriesApi.listCategoriesAsync(acceptVersion, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Category

Use this endpoint to create a new custom category for a specific `user`.

```java
CompletableFuture<ApiResponse<CategoryResponseBody>> createCategoryAsync(
    final String acceptVersion,
    final String userGuid,
    final CategoryCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`CategoryCreateRequestBody`](../../doc/models/category-create-request-body.md) | Body, Required | Custom category object to be created |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CategoryResponseBody`](../../doc/models/category-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
CategoryCreateRequestBody body = new CategoryCreateRequestBody.Builder()
    .build();

categoriesApi.createCategoryAsync(acceptVersion, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Default Categories by User

Use this endpoint to retrieve a list of all the default categories and subcategories, scoped by user, offered within the MX Platform API. In other words, each item in the returned list will have its `is_default` field set to `true`. There are currently 119 default categories and subcategories. Both the _list default categories_ and _list default categories by user_ endpoints return the same results. The different routes are provided for convenience.

```java
CompletableFuture<ApiResponse<CategoriesResponseBody>> listDefaultCategoriesByUserAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CategoriesResponseBody`](../../doc/models/categories-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

categoriesApi.listDefaultCategoriesByUserAsync(acceptVersion, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Category

Use this endpoint to delete a specific custom category according to its unique GUID. The API will respond with an empty object and a status of `204 No Content`.

```java
CompletableFuture<ApiResponse<Void>> deleteCategoryAsync(
    final String acceptVersion,
    final String categoryGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `categoryGuid` | `String` | Template, Required | The unique id for a `category`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`void`

## Example Usage

```java
String acceptVersion = "v20250224";
String categoryGuid = "CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

categoriesApi.deleteCategoryAsync(acceptVersion, categoryGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Category

Use this endpoint to read the attributes of either a default category or a custom category.

```java
CompletableFuture<ApiResponse<CategoryResponseBody>> readCategoryAsync(
    final String acceptVersion,
    final String categoryGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `categoryGuid` | `String` | Template, Required | The unique id for a `category`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CategoryResponseBody`](../../doc/models/category-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String categoryGuid = "CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

categoriesApi.readCategoryAsync(acceptVersion, categoryGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Category

Use this endpoint to update the attributes of a custom category according to its unique GUID.

```java
CompletableFuture<ApiResponse<CategoryResponseBody>> updateCategoryAsync(
    final String acceptVersion,
    final String categoryGuid,
    final String userGuid,
    final CategoryUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `categoryGuid` | `String` | Template, Required | The unique id for a `category`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`CategoryUpdateRequestBody`](../../doc/models/category-update-request-body.md) | Body, Required | Category object to be updated (While no single parameter is required, the `category` object cannot be empty) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CategoryResponseBody`](../../doc/models/category-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String categoryGuid = "CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
CategoryUpdateRequestBody body = new CategoryUpdateRequestBody.Builder()
    .build();

categoriesApi.updateCategoryAsync(acceptVersion, categoryGuid, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

