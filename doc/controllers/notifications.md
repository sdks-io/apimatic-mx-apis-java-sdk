# Notifications

You can only use notifications endpoints if you’re using the MX mobile application.

All notifications created through the API will be of notification type `API_NOTIFICATION`, channel `PUSH`, and will not be associated to an entity. No other channels are supported.

The read and list endpoints can return any notification associated with the `user`, including notifications created by MX for other channels besides `PUSH`.

```java
NotificationsApi notificationsApi = client.getNotificationsApi();
```

## Class Name

`NotificationsApi`

## Methods

* [Create Notification](../../doc/controllers/notifications.md#create-notification)
* [List Notifications](../../doc/controllers/notifications.md#list-notifications)
* [Read Notifications](../../doc/controllers/notifications.md#read-notifications)


# Create Notification

All notifications created through the API will be of notification type `API_NOTIFICATION`, channel `PUSH`, and will not be associated to an entity.  No other channels are supported.  This will only have an effect for clients using an MX mobile application.

```java
CompletableFuture<ApiResponse<NotificationResponseBody>> createNotificationAsync(
    final String userGuid,
    final String acceptVersion,
    final NotificationRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `body` | [`NotificationRequestBody`](../../doc/models/notification-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`NotificationResponseBody`](../../doc/models/notification-response-body.md).

## Example Usage

```java
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String acceptVersion = "v20250224";
NotificationRequestBody body = new NotificationRequestBody.Builder()
    .build();

notificationsApi.createNotificationAsync(userGuid, acceptVersion, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Notifications

All notifications for the user can be listed, including notifications created by MX for other channels besides `PUSH`.

```java
CompletableFuture<ApiResponse<NotificationsResponseBody>> listNotificationsAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`NotificationsResponseBody`](../../doc/models/notifications-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

notificationsApi.listNotificationsAsync(acceptVersion, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Notifications

Can pull up any notification associated with the user, including notifications created by MX for other channels besides `PUSH`.

```java
CompletableFuture<ApiResponse<NotificationResponseBody>> readNotificationsAsync(
    final String userGuid,
    final String notificationGuid,
    final String acceptVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `notificationGuid` | `String` | Template, Required | The unique identifier for notifications. Defined by MX. |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`NotificationResponseBody`](../../doc/models/notification-response-body.md).

## Example Usage

```java
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
String notificationGuid = "NTF-b53294f5-2356-4782-9f81-ae064c42b40a";
String acceptVersion = "v20250224";

notificationsApi.readNotificationsAsync(userGuid, notificationGuid, acceptVersion).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

