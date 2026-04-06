# Microdeposits

Microdeposits is an additional verification method that allows you to verify account details and navigate the process of using microdeposits and the automated clearing house (ACH) system.

Make two, small ACH deposits into a consumer's account using the provided account and routing number. You can then require that the end user confirm the exact amount of each deposit to verify that they own the account and meet NACHA’s account verification.

For more info, including process flows, setting block lists, and more, see [Microdeposits](docs.mx.com/products/connectivity/microdeposits).

```java
MicrodepositsApi microdepositsApi = client.getMicrodepositsApi();
```

## Class Name

`MicrodepositsApi`

## Methods

* [List User Microdeposits](../../doc/controllers/microdeposits.md#list-user-microdeposits)
* [Create Microdeposit](../../doc/controllers/microdeposits.md#create-microdeposit)
* [Delete Microdeposit](../../doc/controllers/microdeposits.md#delete-microdeposit)
* [Read User Microdeposit](../../doc/controllers/microdeposits.md#read-user-microdeposit)
* [Verify Microdeposit](../../doc/controllers/microdeposits.md#verify-microdeposit)
* [List User Verifications](../../doc/controllers/microdeposits.md#list-user-verifications)


# List User Microdeposits

Use this endpoint to read the attributes of a specific microdeposit according to its unique GUID.

```java
CompletableFuture<ApiResponse<MicrodepositsResponseBody>> listUserMicrodepositsAsync(
    final String acceptVersion,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MicrodepositsResponseBody`](../../doc/models/microdeposits-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

microdepositsApi.listUserMicrodepositsAsync(acceptVersion, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Microdeposit

Use this endpoint to create or pre-initiate a microdeposit. The response will include the new microdeposit record with a status of `INITIATED` or `PREINITIATED` respectively.

To pre-initiate a microdeposit, you only need to set `email` (string), `first_name` (string), and `last_name` (string) in the request body.

Pre-initiating a microdeposit allows you to pass the end user's first name, last name, and email if this data has already been collected. If the end user selects an institution which requires the microdeposit flow, the pre-initiated `micro_deposit` will be used and the Connect Widget step that normally requests this info from the end user will be skipped. However, if the end user selects an institution which supports IAV, the pre-initiated `micro_deposit` will be deleted and IAV will be used instead. When requesting a Connect Widget URL after pre-initiating, make sure to set the `current_microdeposit_guid` to the resulting microdeposit's `guid` and set `data_request.products` to include `account_verification`. If you use this enhanced flow, a `micro_deposit` should be pre-initiated for all connect sessions in verification mode. After pre-initiating a microdeposit, pass the GUID to the config as `current_microdeposit_guid` and set `data_request.products` to include `account_verification` when requesting a Connect URL.  Pre-initiating a microdeposit is optional. If you choose to implement this flow, it should be used for all Connect Widget sessions in verification mode.

```java
CompletableFuture<ApiResponse<MicrodepositResponseBody>> createMicrodepositAsync(
    final String acceptVersion,
    final String userGuid,
    final MicrodepositRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`MicrodepositRequestBody`](../../doc/models/microdeposit-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MicrodepositResponseBody`](../../doc/models/microdeposit-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
MicrodepositRequestBody body = new MicrodepositRequestBody.Builder()
    .build();

microdepositsApi.createMicrodepositAsync(acceptVersion, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Microdeposit

Use this endpoint to delete the specified microdeposit.

```java
CompletableFuture<ApiResponse<Void>> deleteMicrodepositAsync(
    final String acceptVersion,
    final String microDepositGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `microDepositGuid` | `String` | Template, Required | The unique identifier for the microdeposit. Defined by MX. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`void`

## Example Usage

```java
String acceptVersion = "v20250224";
String microDepositGuid = "MIC-09ba578e-8448-4f7f-89e1-b62ff2517edb";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

microdepositsApi.deleteMicrodepositAsync(acceptVersion, microDepositGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read User Microdeposit

Use this endpoint to read the attributes of a specific microdeposit according to its  unique GUID. <br></br> Webhooks for microdeposit status changes are triggered when a  status changes. The actual status of the microdeposit guid updates every minute. You may  force a status update by calling the read microdeposit endpoint.

```java
CompletableFuture<ApiResponse<MicrodepositResponseBody>> readUserMicrodepositAsync(
    final String acceptVersion,
    final String microDepositGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `microDepositGuid` | `String` | Template, Required | The unique identifier for the microdeposit. Defined by MX. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MicrodepositResponseBody`](../../doc/models/microdeposit-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String microDepositGuid = "MIC-09ba578e-8448-4f7f-89e1-b62ff2517edb";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

microdepositsApi.readUserMicrodepositAsync(acceptVersion, microDepositGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Verify Microdeposit

Use this endpoint to verify the amounts deposited into the account during a microdeposit verification. The verification has not successfully completed until the `status` is `VERIFIED`. Poll the `/users/{user_guid}/micro_deposits/{micro_deposit_guid}` (read microdeposit) endpoint until you see this status or an error state.

```java
CompletableFuture<ApiResponse<MicrodepositResponseBody>> verifyMicrodepositAsync(
    final String acceptVersion,
    final String microDepositGuid,
    final MicrodepositVerifyRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `microDepositGuid` | `String` | Template, Required | The unique identifier for the microdeposit. Defined by MX. |
| `body` | [`MicrodepositVerifyRequestBody`](../../doc/models/microdeposit-verify-request-body.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MicrodepositResponseBody`](../../doc/models/microdeposit-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String microDepositGuid = "MIC-09ba578e-8448-4f7f-89e1-b62ff2517edb";
microdepositsApi.verifyMicrodepositAsync(acceptVersion, microDepositGuid, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List User Verifications

This endpoint returns a list of the account verifications associated with the user, as well as the status of those verifications.

```java
CompletableFuture<ApiResponse<MicrodepositResponseBody>> listUserVerificationsAsync(
    final String acceptVersion,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MicrodepositResponseBody`](../../doc/models/microdeposit-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

microdepositsApi.listUserVerificationsAsync(acceptVersion, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

