# Manageddata Deprecated

```java
ManageddataDeprecatedApi manageddataDeprecatedApi = client.getManageddataDeprecatedApi();
```

## Class Name

`ManageddataDeprecatedApi`

## Methods

* [List Managed Institutions](../../doc/controllers/manageddata-deprecated.md#list-managed-institutions)
* [List Managed Members](../../doc/controllers/manageddata-deprecated.md#list-managed-members)
* [Create Managed Member](../../doc/controllers/manageddata-deprecated.md#create-managed-member)
* [Delete Managed Member](../../doc/controllers/manageddata-deprecated.md#delete-managed-member)
* [Read Managed Member](../../doc/controllers/manageddata-deprecated.md#read-managed-member)
* [Update Managed Member](../../doc/controllers/manageddata-deprecated.md#update-managed-member)
* [List Managed Accounts](../../doc/controllers/manageddata-deprecated.md#list-managed-accounts)
* [Create Managed Account](../../doc/controllers/manageddata-deprecated.md#create-managed-account)
* [Delete Managed Account](../../doc/controllers/manageddata-deprecated.md#delete-managed-account)
* [Read Managed Account](../../doc/controllers/manageddata-deprecated.md#read-managed-account)
* [Update Managed Account](../../doc/controllers/manageddata-deprecated.md#update-managed-account)
* [List Managed Transactions](../../doc/controllers/manageddata-deprecated.md#list-managed-transactions)
* [Create Managed Transaction](../../doc/controllers/manageddata-deprecated.md#create-managed-transaction)
* [Delete Managed Transaction](../../doc/controllers/manageddata-deprecated.md#delete-managed-transaction)
* [Read Managed Transaction](../../doc/controllers/manageddata-deprecated.md#read-managed-transaction)
* [Update Managed Transaction](../../doc/controllers/manageddata-deprecated.md#update-managed-transaction)


# List Managed Institutions

**This endpoint is deprecated.**

This endpoint returns a list of institutions which can be used to create partner-managed members.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration)
:::

```java
CompletableFuture<ApiResponse<InstitutionsResponseBody>> listManagedInstitutionsAsync(
    final String acceptVersion,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`InstitutionsResponseBody`](../../doc/models/institutions-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
Integer page = 1;
Integer recordsPerPage = 10;

manageddataDeprecatedApi.listManagedInstitutionsAsync(acceptVersion, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Managed Members

**This endpoint is deprecated.**

This endpoint returns a list of all the partner-managed members associated with the specified `user`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```java
CompletableFuture<ApiResponse<MembersResponseBody>> listManagedMembersAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MembersResponseBody`](../../doc/models/members-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

manageddataDeprecatedApi.listManagedMembersAsync(acceptVersion, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Managed Member

**This endpoint is deprecated.**

Use this endpoint to create a new partner-managed `member`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```java
CompletableFuture<ApiResponse<MemberResponseBody>> createManagedMemberAsync(
    final String acceptVersion,
    final String userGuid,
    final ManagedMemberCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedMemberCreateRequestBody`](../../doc/models/managed-member-create-request-body.md) | Body, Required | Managed member to be created. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
ManagedMemberCreateRequestBody body = new ManagedMemberCreateRequestBody.Builder()
    .build();

manageddataDeprecatedApi.createManagedMemberAsync(acceptVersion, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Managed Member

**This endpoint is deprecated.**

Use this endpoint to delete the specified partner-managed `member`. The endpoint will respond with a status of `204 No Content` without a resource.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```java
CompletableFuture<ApiResponse<Void>> deleteManagedMemberAsync(
    final String acceptVersion,
    final String memberGuid,
    final String accept,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |
| `accept` | `String` | Header, Required | Specifies the media type expected in the response. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`void`

## Example Usage

```java
String acceptVersion = "v20250224";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String accept = "application/json";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

manageddataDeprecatedApi.deleteManagedMemberAsync(acceptVersion, memberGuid, accept, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Managed Member

**This endpoint is deprecated.**

This endpoint returns the attributes of the specified partner-managed`member`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```java
CompletableFuture<ApiResponse<MemberResponseBody>> readManagedMemberAsync(
    final String acceptVersion,
    final String memberGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

manageddataDeprecatedApi.readManagedMemberAsync(acceptVersion, memberGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Managed Member

**This endpoint is deprecated.**

Use this endpoint to update the attributes of the specified partner_managed `member`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```java
CompletableFuture<ApiResponse<MemberResponseBody>> updateManagedMemberAsync(
    final String acceptVersion,
    final String memberGuid,
    final String userGuid,
    final ManagedMemberUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedMemberUpdateRequestBody`](../../doc/models/managed-member-update-request-body.md) | Body, Required | Managed member object to be updated (While no single parameter is required, the request body can't be empty).<br><br>:::warning Deprecated<br>This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).<br>::: |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
ManagedMemberUpdateRequestBody body = new ManagedMemberUpdateRequestBody.Builder()
    .build();

manageddataDeprecatedApi.updateManagedMemberAsync(acceptVersion, memberGuid, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Managed Accounts

**This endpoint is deprecated.**

Use this endpoint to retrieve a list of all the partner-managed accounts associated with the given partner-managed member.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```java
CompletableFuture<ApiResponse<AccountsResponseBody>> listManagedAccountsAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AccountsResponseBody`](../../doc/models/accounts-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

manageddataDeprecatedApi.listManagedAccountsAsync(acceptVersion, memberGuid, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Managed Account

**This endpoint is deprecated.**

Use this endpoint to create a partner-managed account.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```java
CompletableFuture<ApiResponse<AccountResponseBody>> createManagedAccountAsync(
    final String acceptVersion,
    final String memberGuid,
    final String userGuid,
    final ManagedAccountCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedAccountCreateRequestBody`](../../doc/models/managed-account-create-request-body.md) | Body, Required | Managed account to be created. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AccountResponseBody`](../../doc/models/account-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
ManagedAccountCreateRequestBody body = new ManagedAccountCreateRequestBody.Builder()
    .build();

manageddataDeprecatedApi.createManagedAccountAsync(acceptVersion, memberGuid, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Managed Account

**This endpoint is deprecated.**

Use this endpoint to delete a partner-managed account according to its unique GUID. If successful, the API will respond with a status of `204 No Content`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```java
CompletableFuture<ApiResponse<Void>> deleteManagedAccountAsync(
    final String acceptVersion,
    final String accountGuid,
    final String memberGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accountGuid` | `String` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`void`

## Example Usage

```java
String acceptVersion = "v20250224";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

manageddataDeprecatedApi.deleteManagedAccountAsync(acceptVersion, accountGuid, memberGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Managed Account

**This endpoint is deprecated.**

Use this endpoint to read the attributes of a partner-managed account according to its unique guid.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```java
CompletableFuture<ApiResponse<AccountResponseBody>> readManagedAccountAsync(
    final String acceptVersion,
    final String accountGuid,
    final String memberGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accountGuid` | `String` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AccountResponseBody`](../../doc/models/account-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

manageddataDeprecatedApi.readManagedAccountAsync(acceptVersion, accountGuid, memberGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Managed Account

**This endpoint is deprecated.**

Use this endpoint to update the attributes of a partner-managed account according to its unique GUID.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```java
CompletableFuture<ApiResponse<AccountResponseBody>> updateManagedAccountAsync(
    final String acceptVersion,
    final String accountGuid,
    final String memberGuid,
    final String userGuid,
    final ManagedAccountUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accountGuid` | `String` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedAccountUpdateRequestBody`](../../doc/models/managed-account-update-request-body.md) | Body, Required | Managed account object to be updated (While no single parameter is required, the request body can't be empty). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AccountResponseBody`](../../doc/models/account-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
ManagedAccountUpdateRequestBody body = new ManagedAccountUpdateRequestBody.Builder()
    .build();

manageddataDeprecatedApi.updateManagedAccountAsync(acceptVersion, accountGuid, memberGuid, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Managed Transactions

**This endpoint is deprecated.**

This endpoint returns a list of all the partner-managed transactions associated with the specified `account`, scoped through a `user` and a `member`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```java
CompletableFuture<ApiResponse<TransactionsResponseBody>> listManagedTransactionsAsync(
    final String acceptVersion,
    final String accountGuid,
    final String memberGuid,
    final String userGuid,
    final Integer page,
    final String fromDate,
    final String toDate,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accountGuid` | `String` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `fromDate` | `String` | Query, Optional | Filter transactions from this date. This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 120 days ago if not provided. |
| `toDate` | `String` | Query, Optional | Filter transactions to this date (at midnight). This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 5 days forward from the day the request is made to capture pending transactions. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionsResponseBody`](../../doc/models/transactions-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
String fromDate = "2024-02-01";
String toDate = "2024-08-28";
Integer recordsPerPage = 10;

manageddataDeprecatedApi.listManagedTransactionsAsync(acceptVersion, accountGuid, memberGuid, userGuid, page, fromDate, toDate, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Managed Transaction

**This endpoint is deprecated.**

Use this endpoint to create a new partner-managed `transaction`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```java
CompletableFuture<ApiResponse<TransactionResponseBody>> createManagedTransactionAsync(
    final String acceptVersion,
    final String accountGuid,
    final String memberGuid,
    final String userGuid,
    final ManagedTransactionCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accountGuid` | `String` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedTransactionCreateRequestBody`](../../doc/models/managed-transaction-create-request-body.md) | Body, Required | Managed transaction to be created. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionResponseBody`](../../doc/models/transaction-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
ManagedTransactionCreateRequestBody body = new ManagedTransactionCreateRequestBody.Builder()
    .build();

manageddataDeprecatedApi.createManagedTransactionAsync(acceptVersion, accountGuid, memberGuid, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Managed Transaction

**This endpoint is deprecated.**

Use this endpoint to delete the specified partner-managed `transaction`. The endpoint will respond with a status of `204 No Content` without a resource.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```java
CompletableFuture<ApiResponse<Void>> deleteManagedTransactionAsync(
    final String acceptVersion,
    final String accountGuid,
    final String memberGuid,
    final String transactionGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accountGuid` | `String` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |
| `transactionGuid` | `String` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`void`

## Example Usage

```java
String acceptVersion = "v20250224";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String transactionGuid = "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

manageddataDeprecatedApi.deleteManagedTransactionAsync(acceptVersion, accountGuid, memberGuid, transactionGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Managed Transaction

**This endpoint is deprecated.**

Requests to this endpoint will return the attributes of the specified partner-managed `transaction`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```java
CompletableFuture<ApiResponse<TransactionResponseBody>> readManagedTransactionAsync(
    final String acceptVersion,
    final String accountGuid,
    final String memberGuid,
    final String transactionGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accountGuid` | `String` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |
| `transactionGuid` | `String` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionResponseBody`](../../doc/models/transaction-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String transactionGuid = "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

manageddataDeprecatedApi.readManagedTransactionAsync(acceptVersion, accountGuid, memberGuid, transactionGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Managed Transaction

**This endpoint is deprecated.**

Use this endpoint to update the attributes of the specified partner_managed `transaction`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```java
CompletableFuture<ApiResponse<TransactionResponseBody>> updateManagedTransactionAsync(
    final String acceptVersion,
    final String accountGuid,
    final String memberGuid,
    final String transactionGuid,
    final String userGuid,
    final ManagedTransactionUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accountGuid` | `String` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |
| `transactionGuid` | `String` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedTransactionUpdateRequestBody`](../../doc/models/managed-transaction-update-request-body.md) | Body, Required | Managed transaction object to be updated (While no single parameter is required, the request body can't be empty) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TransactionResponseBody`](../../doc/models/transaction-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String transactionGuid = "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
ManagedTransactionUpdateRequestBody body = new ManagedTransactionUpdateRequestBody.Builder()
    .build();

manageddataDeprecatedApi.updateManagedTransactionAsync(acceptVersion, accountGuid, memberGuid, transactionGuid, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

