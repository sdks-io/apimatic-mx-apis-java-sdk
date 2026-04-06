# Users

Users represent an end user using the Platform API through your web or mobile app.

Users are created by MX clients and belong to a specific [client](docs.mx.com/products/connectivity/overview/data-architecture/#clients) on the platform.

```java
UsersApi usersApi = client.getUsersApi();
```

## Class Name

`UsersApi`

## Methods

* [List Users](../../doc/controllers/users.md#list-users)
* [Create User](../../doc/controllers/users.md#create-user)
* [Delete User](../../doc/controllers/users.md#delete-user)
* [Read User](../../doc/controllers/users.md#read-user)
* [Update User](../../doc/controllers/users.md#update-user)


# List Users

Use this endpoint to list every user you've created in the MX Platform API.

```java
CompletableFuture<ApiResponse<UsersResponseBody>> listUsersAsync(
    final String acceptVersion,
    final Integer page,
    final Integer recordsPerPage,
    final String id,
    final String email,
    final Boolean isDisabled)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `id` | `String` | Query, Optional | The user `id` to search for. |
| `email` | `String` | Query, Optional | The user `email` to search for. |
| `isDisabled` | `Boolean` | Query, Optional | Search for users that are diabled. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`UsersResponseBody`](../../doc/models/users-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
Integer page = 1;
Integer recordsPerPage = 10;
String id = "u-12324-abdc";
String email = "example@example.com";
Boolean isDisabled = true;

usersApi.listUsersAsync(acceptVersion, page, recordsPerPage, id, email, isDisabled).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create User

Use this endpoint to create a new user. The API will respond with the newly-created user object if successful, containing a `guid` that you'll set as the `user_guid` in other requests when required. Disabling a user means that accounts and transactions associated with it will not be updated in the background by MX. It will also restrict access to that user’s data until they are no longer disabled.

```java
CompletableFuture<ApiResponse<UserResponseBody>> createUserAsync(
    final String acceptVersion,
    final UserCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `body` | [`UserCreateRequestBody`](../../doc/models/user-create-request-body.md) | Body, Required | User object to be created. (None of these parameters are required, but the user object cannot be empty) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`UserResponseBody`](../../doc/models/user-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
UserCreateRequestBody body = new UserCreateRequestBody.Builder()
    .build();

usersApi.createUserAsync(acceptVersion, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete User

Use this endpoint to delete the specified `user`. The response will have a status of `204 No Content` without an object.

:::warning
Deleting a user is permanent. Deleted users can never be restored. For more info, see [Deleting Objects](/api-reference/platform-api/overview/deleting-objects).
:::

```java
CompletableFuture<ApiResponse<Void>> deleteUserAsync(
    final String acceptVersion,
    final String accept,
    final String userIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `accept` | `String` | Header, Required | Specifies the media type expected in the response. |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

`void`

## Example Usage

```java
String acceptVersion = "v20250224";
String accept = "application/json";
String userIdentifier = "user_identifier6";

usersApi.deleteUserAsync(acceptVersion, accept, userIdentifier).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read User

Use this endpoint to read the attributes of a specific user.

```java
CompletableFuture<ApiResponse<UserResponseBody>> readUserAsync(
    final String acceptVersion,
    final String userIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`UserResponseBody`](../../doc/models/user-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userIdentifier = "user_identifier6";

usersApi.readUserAsync(acceptVersion, userIdentifier).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update User

Use this endpoint to update the attributes of the specified user.

```java
CompletableFuture<ApiResponse<UserResponseBody>> updateUserAsync(
    final String acceptVersion,
    final String userIdentifier,
    final UserUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userIdentifier` | `String` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `body` | [`UserUpdateRequestBody`](../../doc/models/user-update-request-body.md) | Body, Required | User object to be updated (None of these parameters are required, but the user object cannot be empty.) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`UserResponseBody`](../../doc/models/user-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userIdentifier = "user_identifier6";
UserUpdateRequestBody body = new UserUpdateRequestBody.Builder()
    .build();

usersApi.updateUserAsync(acceptVersion, userIdentifier, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

