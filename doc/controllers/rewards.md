# Rewards

```java
RewardsApi rewardsApi = client.getRewardsApi();
```

## Class Name

`RewardsApi`

## Methods

* [Fetch Rewards](../../doc/controllers/rewards.md#fetch-rewards)
* [List Rewards](../../doc/controllers/rewards.md#list-rewards)
* [Read Rewards](../../doc/controllers/rewards.md#read-rewards)
* [Credit Card](../../doc/controllers/rewards.md#credit-card)


# Fetch Rewards

Calling this endpoint initiates an aggregation-type event which will gather the member's rewards information, as well as account and transaction information. Rewards data is also gathered with daily background aggregations. Member and Rewards guids are defined by MX.

```java
CompletableFuture<ApiResponse<MemberResponseBody>> fetchRewardsAsync(
    final String acceptVersion,
    final String userIdentifier,
    final String memberIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `String` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userIdentifier = "user_identifier6";
String memberIdentifier = "member_identifier8";

rewardsApi.fetchRewardsAsync(acceptVersion, userIdentifier, memberIdentifier).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Rewards

Use this endpoint to list all the `rewards` associated with a specified `member`. Member guids are defined by MX.

```java
CompletableFuture<ApiResponse<RewardsResponseBody>> listRewardsAsync(
    final String acceptVersion,
    final String userGuid,
    final String memberGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`RewardsResponseBody`](../../doc/models/rewards-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";

rewardsApi.listRewardsAsync(acceptVersion, userGuid, memberGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Rewards

Use this endpoint to read a specific `reward` based on its unique GUID. Member and Rewards guids are defined by MX.

```java
CompletableFuture<ApiResponse<RewardResponseBody>> readRewardsAsync(
    final String acceptVersion,
    final String userGuid,
    final String memberGuid,
    final String rewardGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `memberGuid` | `String` | Template, Required | The unique id for a `member`. |
| `rewardGuid` | `String` | Template, Required | The unique identifier for the rewards. Defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`RewardResponseBody`](../../doc/models/reward-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
String rewardGuid = "RWD-fa7537f3-48aa-a683-a02a-b324322f54";

rewardsApi.readRewardsAsync(acceptVersion, userGuid, memberGuid, rewardGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Credit Card

This endpoint returns the specified `credit_card_product` according to the unique GUID.

```java
CompletableFuture<ApiResponse<CreditCardProductResponse>> creditCardAsync(
    final String acceptVersion,
    final String creditCardProductGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `creditCardProductGuid` | `String` | Template, Required | The required `credit_card_product_guid` can be found on the `account` object. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CreditCardProductResponse`](../../doc/models/credit-card-product-response.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String creditCardProductGuid = "credit_card_product_guid";

rewardsApi.creditCardAsync(acceptVersion, creditCardProductGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

