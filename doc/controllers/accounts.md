# Accounts

The Accounts endpoints represent a user's checking, savings, mortgage, 401(k), or other types of accounts held by a financial institution.

An account belongs to a `member`, which represents the user's overall relationship with a particular financial institution. A checking account may be just one part of a larger relationship that could also include a car loan and a savings account.

Accounts—and the transactions associated with them—are updated every 24 hours, unless the associated `user` is disabled.

You can also create manual accounts. Since a manual account has no credentials tied to the member, the account will never aggregate or include data from a data feed. All manual accounts are automatically created under the Manual Institution member.

```java
AccountsApi accountsApi = client.getAccountsApi();
```

## Class Name

`AccountsApi`

## Methods

* [List User Accounts](../../doc/controllers/accounts.md#list-user-accounts)
* [Create Manual Account](../../doc/controllers/accounts.md#create-manual-account)
* [Read Account](../../doc/controllers/accounts.md#read-account)
* [Delete Manual Account](../../doc/controllers/accounts.md#delete-manual-account)
* [List Account Numbers by Account](../../doc/controllers/accounts.md#list-account-numbers-by-account)
* [Block Account](../../doc/controllers/accounts.md#block-account)
* [Merge Accounts](../../doc/controllers/accounts.md#merge-accounts)
* [List Account Balances by Month](../../doc/controllers/accounts.md#list-account-balances-by-month)
* [List Account Numbers by Member](../../doc/controllers/accounts.md#list-account-numbers-by-member)
* [List Account Owners by Member](../../doc/controllers/accounts.md#list-account-owners-by-member)
* [List Member Accounts](../../doc/controllers/accounts.md#list-member-accounts)
* [Read Account by Member](../../doc/controllers/accounts.md#read-account-by-member)
* [Update Account by Member](../../doc/controllers/accounts.md#update-account-by-member)


# List User Accounts

This endpoint returns a list of all the accounts associated with the specified `user`.
:::warning Account Numbers
This request will not return the full account number. It may return the last four digits of the account number if that information has been provided during aggregation. If you need the full account number, please refer to [List account numbers by member](/api-reference/platform-api/reference/list-account-numbers-by-member/) or [List account numbers by account](/api-reference/platform-api/reference/list-account-numbers-by-account/).
:::

```java
CompletableFuture<ApiResponse<AccountsResponseBody>> listUserAccountsAsync(
    final String acceptVersion,
    final String accept,
    final String userIdentifier,
    final Integer page,
    final Boolean memberIsManagedByUser,
    final Boolean isManual,
    final Integer recordsPerPage,
    final String useCase)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accept` | `String` | Header, Required | Specifies the media type expected in the response. |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `memberIsManagedByUser` | `Boolean` | Query, Optional | List only accounts whose member is managed by the user. |
| `isManual` | `Boolean` | Query, Optional | List only accounts that were manually created. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `useCase` | `String` | Query, Optional | The use case associated with the member. Valid values are `PFM` and `MONEY_MOVEMENT`. For example, you can append either `?use_case=PFM` or `?use_case=MONEY_MOVEMENT`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AccountsResponseBody`](../../doc/models/accounts-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String accept = "application/json";
String userIdentifier = "user_identifier6";
Integer page = 1;
Boolean memberIsManagedByUser = true;
Boolean isManual = true;
Integer recordsPerPage = 10;

accountsApi.listUserAccountsAsync(acceptVersion, accept, userIdentifier, page, memberIsManagedByUser, isManual, recordsPerPage, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Manual Account

This endpoint can only be used to create manual accounts. Creating a manual account will automatically create it under the Manual Institution member. Since a manual account has no credentials tied to the member, the account will never aggregate or include data from a data feed.
:::warning
You must use the user `guid` when setting `user_identifier` in the path.
:::

```java
CompletableFuture<ApiResponse<AccountResponseBody>> createManualAccountAsync(
    final String acceptVersion,
    final String userIdentifier,
    final AccountCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `body` | [`AccountCreateRequestBody`](../../doc/models/account-create-request-body.md) | Body, Required | Manual account object to be created. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AccountResponseBody`](../../doc/models/account-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userIdentifier = "user_identifier6";
AccountCreateRequestBody body = new AccountCreateRequestBody.Builder()
    .build();

accountsApi.createManualAccountAsync(acceptVersion, userIdentifier, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Account

This endpoint returns the specified `account` resource.

```java
CompletableFuture<ApiResponse<AccountResponseBody>> readAccountAsync(
    final String acceptVersion,
    final String accountGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accountGuid` | `String` | Template, Required | The unique id for an `account`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AccountResponseBody`](../../doc/models/account-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

accountsApi.readAccountAsync(acceptVersion, accountGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Manual Account

This endpoint deletes accounts that were manually created. The API will respond with an empty object and a status of `204 No Content`.

```java
CompletableFuture<ApiResponse<Void>> deleteManualAccountAsync(
    final String acceptVersion,
    final String accountGuid,
    final String accept,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accountGuid` | `String` | Template, Required | The unique id for an `account`. |
| `accept` | `String` | Header, Required | Specifies the media type expected in the response. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`void`

## Example Usage

```java
String acceptVersion = "v20250224";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
String accept = "application/json";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

accountsApi.deleteManualAccountAsync(acceptVersion, accountGuid, accept, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Account Numbers by Account

This endpoint returns a list of account numbers associated with the specified `account`.

```java
CompletableFuture<ApiResponse<AccountNumbersResponseBody>> listAccountNumbersByAccountAsync(
    final String acceptVersion,
    final String accountIdentifier,
    final String userIdentifier,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accountIdentifier` | `String` | Template, Required | Use either the account `id` you defined or the MX-defined account `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AccountNumbersResponseBody`](../../doc/models/account-numbers-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String accountIdentifier = "account_identifier0";
String userIdentifier = "user_identifier6";
Integer page = 1;
Integer recordsPerPage = 10;

accountsApi.listAccountNumbersByAccountAsync(acceptVersion, accountIdentifier, userIdentifier, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Block Account

This endpoint is used to delete existing data and block new data from being stored on the specified account. This may be necessary to comply with certain rules, regulations, or standards. This endpoint also:

- Immediately and permanently deletes most data from the account object. Certain information is retained that is necessary for MX to prevent the account from being re-added.
- Prevents MX from creating or storing any additional data associated with the account, for example transactions, holdings, statements, and so on.
- Immediately and permanently deletes all data associated with the account, for example transactions, holdings, statements, etc.
  This action is scoped to the member the account belongs to. This means that if the real world account is connected or reconnected via another member, the block will have no effect on that account.
  This action cannot be taken on accounts where `is_manual` is `true`.
  Objects deleted as a result of blocking an account will issue a webhook for that object with the action set to deleted. For example, account deleted, transaction deleted, and so on. There is no special webhook or action for blocking.

```java
CompletableFuture<ApiResponse<Void>> blockAccountAsync(
    final String acceptVersion,
    final String accountGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accountGuid` | `String` | Template, Required | The unique id for an `account`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`void`

## Example Usage

```java
String acceptVersion = "v20250224";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

accountsApi.blockAccountAsync(acceptVersion, accountGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Merge Accounts

Merge two or more financial accounts that an end user has identified as duplicates.
Provide at least two account GUIDs belonging to the same user.
:::danger

The response will return a single consolidated account. Any other accounts you provided that were not included in the response will be deleted.
This is a destructive action and can't be undone.

:::

```java
CompletableFuture<ApiResponse<AccountResponseBody>> mergeAccountsAsync(
    final String acceptVersion,
    final String userGuid,
    final AccountsMergeRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`AccountsMergeRequestBody`](../../doc/models/accounts-merge-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AccountResponseBody`](../../doc/models/account-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
AccountsMergeRequestBody body = new AccountsMergeRequestBody.Builder()
    .build();

accountsApi.mergeAccountsAsync(acceptVersion, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Account Balances by Month

Use this endpoint to list all monthly account balances associated with an account GUID. Setting `from_date` returns account balances starting from the set month. Setting `to_date` returns account balances ending with the set month.

```java
CompletableFuture<ApiResponse<MonthlyAccountBalancesResponseBody>> listAccountBalancesByMonthAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MonthlyAccountBalancesResponseBody`](../../doc/models/monthly-account-balances-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
String fromDate = "2024-02-01";
String toDate = "2024-08-28";

accountsApi.listAccountBalancesByMonthAsync(acceptVersion, userGuid, accountGuid, fromDate, toDate).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Account Numbers by Member

This endpoint returns a list of account numbers associated with the specified `member`.

```java
CompletableFuture<ApiResponse<AccountNumbersResponseBody>> listAccountNumbersByMemberAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AccountNumbersResponseBody`](../../doc/models/account-numbers-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

accountsApi.listAccountNumbersByMemberAsync(acceptVersion, memberGuid, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Account Owners by Member

This endpoint returns an array with information about every account associated with a particular member.

```java
CompletableFuture<ApiResponse<AccountOwnersResponseBody>> listAccountOwnersByMemberAsync(
    final String acceptVersion,
    final String memberIdentifier,
    final String userIdentifier,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `memberIdentifier` | `String` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AccountOwnersResponseBody`](../../doc/models/account-owners-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String memberIdentifier = "member_identifier8";
String userIdentifier = "user_identifier6";
Integer page = 1;
Integer recordsPerPage = 10;

accountsApi.listAccountOwnersByMemberAsync(acceptVersion, memberIdentifier, userIdentifier, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Member Accounts

This endpoint returns a list of all the accounts associated with the specified `member`.

```java
CompletableFuture<ApiResponse<AccountsResponseBody>> listMemberAccountsAsync(
    final String acceptVersion,
    final String userIdentifier,
    final String memberIdentifier,
    final Boolean memberIsManagedByUser,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `String` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIsManagedByUser` | `Boolean` | Query, Optional | List only accounts whose member is managed by the user. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AccountsResponseBody`](../../doc/models/accounts-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userIdentifier = "user_identifier6";
String memberIdentifier = "member_identifier8";
Boolean memberIsManagedByUser = true;
Integer page = 1;
Integer recordsPerPage = 10;

accountsApi.listMemberAccountsAsync(acceptVersion, userIdentifier, memberIdentifier, memberIsManagedByUser, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Account by Member

This endpoint allows you to read the attributes of an `account` resource.

```java
CompletableFuture<ApiResponse<AccountResponseBody>> readAccountByMemberAsync(
    final String acceptVersion,
    final String accountIdentifier,
    final String memberIdentifier,
    final String userIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accountIdentifier` | `String` | Template, Required | Use either the account `id` you defined or the MX-defined account `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `String` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AccountResponseBody`](../../doc/models/account-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String accountIdentifier = "account_identifier0";
String memberIdentifier = "member_identifier8";
String userIdentifier = "user_identifier6";

accountsApi.readAccountByMemberAsync(acceptVersion, accountIdentifier, memberIdentifier, userIdentifier).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Account by Member

This endpoint allows you to update certain attributes of an `account` resource, including manual accounts. For manual accounts, you can update every field listed. For aggregated accounts, you can only update `is_business`, `is_hidden` and `metadata`.

```java
CompletableFuture<ApiResponse<AccountResponseBody>> updateAccountByMemberAsync(
    final String acceptVersion,
    final String accountIdentifier,
    final String memberIdentifier,
    final String userIdentifier,
    final AccountUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accountIdentifier` | `String` | Template, Required | Use either the account `id` you defined or the MX-defined account `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `String` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `body` | [`AccountUpdateRequestBody`](../../doc/models/account-update-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AccountResponseBody`](../../doc/models/account-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String accountIdentifier = "account_identifier0";
String memberIdentifier = "member_identifier8";
String userIdentifier = "user_identifier6";
AccountUpdateRequestBody body = new AccountUpdateRequestBody.Builder()
    .build();

accountsApi.updateAccountByMemberAsync(acceptVersion, accountIdentifier, memberIdentifier, userIdentifier, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

