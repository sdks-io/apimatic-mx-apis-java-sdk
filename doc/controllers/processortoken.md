# Processortoken

```java
ProcessortokenApi processortokenApi = client.getProcessortokenApi();
```

## Class Name

`ProcessortokenApi`

## Methods

* [Request Authorization Code](../../doc/controllers/processortoken.md#request-authorization-code)
* [List Tokens](../../doc/controllers/processortoken.md#list-tokens)
* [Request Account Number](../../doc/controllers/processortoken.md#request-account-number)
* [Check Real Time Account Balance](../../doc/controllers/processortoken.md#check-real-time-account-balance)
* [Read Account Balance](../../doc/controllers/processortoken.md#read-account-balance)
* [Get Account Owner Info](../../doc/controllers/processortoken.md#get-account-owner-info)


# Request Authorization Code

Clients use this endpoint to request an authorization code according to the parameters specified in the scope. Clients then pass this code to processors. Processor access is scoped only to the GUIDs and features specified in this request. Before requesting an authorization code which includes a member in the scope, clients must have verified that member.

```java
CompletableFuture<ApiResponse<AuthorizationCodeResponseBody>> requestAuthorizationCodeAsync(
    final String acceptVersion,
    final AuthorizationCodeRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `body` | [`AuthorizationCodeRequestBody`](../../doc/models/authorization-code-request-body.md) | Body, Required | The scope for the authorization code. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AuthorizationCodeResponseBody`](../../doc/models/authorization-code-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
AuthorizationCodeRequestBody body = new AuthorizationCodeRequestBody.Builder()
    .build();

processortokenApi.requestAuthorizationCodeAsync(acceptVersion, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Tokens

View a list of tokens that exist for a user, member, or account.

```java
CompletableFuture<ApiResponse<TokenResponseBody>> listTokensAsync(
    final String acceptVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TokenResponseBody`](../../doc/models/token-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";

processortokenApi.listTokensAsync(acceptVersion).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Request Account Number

Get account information such as routing number and account number, scoped to your access token.

```java
CompletableFuture<ApiResponse<ProcessorAccountNumberBody>> requestAccountNumberAsync(
    final String acceptVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ProcessorAccountNumberBody`](../../doc/models/processor-account-number-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";

processortokenApi.requestAccountNumberAsync(acceptVersion).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Check Real Time Account Balance

Check the real-time account balance using your access token.

```java
CompletableFuture<ApiResponse<MemberResponseBody>> checkRealTimeAccountBalanceAsync(
    final String acceptVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";

processortokenApi.checkRealTimeAccountBalanceAsync(acceptVersion).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Account Balance

Read the account balance (Processors Only)

```java
CompletableFuture<ApiResponse<PaymentAccountBody>> readAccountBalanceAsync(
    final String acceptVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaymentAccountBody`](../../doc/models/payment-account-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";

processortokenApi.readAccountBalanceAsync(acceptVersion).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Account Owner Info

Get account owner information (Processors Only)

```java
CompletableFuture<ApiResponse<ProcessorOwnerBody>> getAccountOwnerInfoAsync(
    final String acceptVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ProcessorOwnerBody`](../../doc/models/processor-owner-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";

processortokenApi.getAccountOwnerInfoAsync(acceptVersion).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

