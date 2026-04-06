# Monthlycashflowprofile

```java
MonthlycashflowprofileApi monthlycashflowprofileApi = client.getMonthlycashflowprofileApi();
```

## Class Name

`MonthlycashflowprofileApi`

## Methods

* [Read Monthly Cash Flow Profile](../../doc/controllers/monthlycashflowprofile.md#read-monthly-cash-flow-profile)
* [Update Monthly Cash Flow Profile](../../doc/controllers/monthlycashflowprofile.md#update-monthly-cash-flow-profile)


# Read Monthly Cash Flow Profile

Read monthly cash flow profile.

```java
CompletableFuture<ApiResponse<MonthlyCashFlowResponseBody>> readMonthlyCashFlowProfileAsync(
    final String userIdentifier,
    final String acceptVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MonthlyCashFlowResponseBody`](../../doc/models/monthly-cash-flow-response-body.md).

## Example Usage

```java
String userIdentifier = "user_identifier6";
String acceptVersion = "v20250224";

monthlycashflowprofileApi.readMonthlyCashFlowProfileAsync(userIdentifier, acceptVersion).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Monthly Cash Flow Profile

Use this endpoint to update the attributes of a `monthly_cash_flow_profile`.

```java
CompletableFuture<ApiResponse<MonthlyCashFlowResponseBody>> updateMonthlyCashFlowProfileAsync(
    final String userIdentifier,
    final String acceptVersion,
    final MonthlyCashFlowProfileRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `body` | [`MonthlyCashFlowProfileRequestBody`](../../doc/models/monthly-cash-flow-profile-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MonthlyCashFlowResponseBody`](../../doc/models/monthly-cash-flow-response-body.md).

## Example Usage

```java
String userIdentifier = "user_identifier6";
String acceptVersion = "v20250224";
MonthlyCashFlowProfileRequestBody body = new MonthlyCashFlowProfileRequestBody.Builder()
    .build();

monthlycashflowprofileApi.updateMonthlyCashFlowProfileAsync(userIdentifier, acceptVersion, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

