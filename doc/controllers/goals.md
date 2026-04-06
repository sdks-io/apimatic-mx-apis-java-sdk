# Goals

Use these endpoints to create and manage goals for a `user`. You can also reposition goals to adjust their priority levels.

Every goal has a track type and a meta type.

The [track type](docs.mx.com/api-reference/platform-api/reference/goals/#goal-track-type) is the overall classification of the goal (debt, savings, retirement, or emergency fund) while the [meta type](docs.mx.com/api-reference/platform-api/reference/goals/#goal-meta-type) is the specific classification (like college, house, vacation, and so on).

```java
GoalsApi goalsApi = client.getGoalsApi();
```

## Class Name

`GoalsApi`

## Methods

* [Create Goal](../../doc/controllers/goals.md#create-goal)
* [List Goals](../../doc/controllers/goals.md#list-goals)
* [Delete Goal](../../doc/controllers/goals.md#delete-goal)
* [Read Goal](../../doc/controllers/goals.md#read-goal)
* [Update Goal](../../doc/controllers/goals.md#update-goal)
* [Reposition Goals](../../doc/controllers/goals.md#reposition-goals)


# Create Goal

Create a goal. This endpoint accepts the optional `MX-Skip-Webhook` header and `skip_webhook` parameter.

```java
CompletableFuture<ApiResponse<GoalResponseBody>> createGoalAsync(
    final String acceptVersion,
    final String userGuid,
    final GoalRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`GoalRequestBody`](../../doc/models/goal-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`GoalResponseBody`](../../doc/models/goal-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
GoalRequestBody body = new GoalRequestBody.Builder()
    .build();

goalsApi.createGoalAsync(acceptVersion, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Goals

List all goals a user can set.

```java
CompletableFuture<ApiResponse<GoalsResponseBody>> listGoalsAsync(
    final String acceptVersion,
    final String accept,
    final String userGuid,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accept` | `String` | Header, Required | Specifies the media type expected in the response. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`GoalsResponseBody`](../../doc/models/goals-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String accept = "application/json";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

goalsApi.listGoalsAsync(acceptVersion, accept, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Goal

Delete a goal.

```java
CompletableFuture<ApiResponse<Void>> deleteGoalAsync(
    final String goalGuid,
    final String userGuid,
    final String acceptVersion,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `goalGuid` | `String` | Template, Required | The unique identifier for a goal. Defined by MX. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accept` | `String` | Header, Required | Specifies the media type expected in the response. |

## Response Type

`void`

## Example Usage

```java
String goalGuid = "goal_guid8";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String acceptVersion = "v20250224";
String accept = "application/json";

goalsApi.deleteGoalAsync(goalGuid, userGuid, acceptVersion, accept).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Goal

Read a specific goal.

```java
CompletableFuture<ApiResponse<GoalResponseBody>> readGoalAsync(
    final String acceptVersion,
    final String goalGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `goalGuid` | `String` | Template, Required | The unique identifier for a goal. Defined by MX. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`GoalResponseBody`](../../doc/models/goal-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String goalGuid = "goal_guid8";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

goalsApi.readGoalAsync(acceptVersion, goalGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Goal

This endpoint updates a specific goal.

```java
CompletableFuture<ApiResponse<GoalResponseBody>> updateGoalAsync(
    final String acceptVersion,
    final String goalGuid,
    final String userGuid,
    final UpdateGoalRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `goalGuid` | `String` | Template, Required | The unique identifier for a goal. Defined by MX. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`UpdateGoalRequestBody`](../../doc/models/update-goal-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`GoalResponseBody`](../../doc/models/goal-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String goalGuid = "goal_guid8";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
UpdateGoalRequestBody body = new UpdateGoalRequestBody.Builder()
    .build();

goalsApi.updateGoalAsync(acceptVersion, goalGuid, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Reposition Goals

This endpoint repositions goal priority levels. If one goal is set to a lower priority, then any other goals need to be adjusted accordingly.

```java
CompletableFuture<ApiResponse<RepositionResponseBody>> repositionGoalsAsync(
    final String acceptVersion,
    final String userGuid,
    final RepositionRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`RepositionRequestBody`](../../doc/models/reposition-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`RepositionResponseBody`](../../doc/models/reposition-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
RepositionRequestBody body = new RepositionRequestBody.Builder()
    .build();

goalsApi.repositionGoalsAsync(acceptVersion, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

