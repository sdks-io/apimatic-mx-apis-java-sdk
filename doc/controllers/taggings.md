# Taggings

Tags and taggings are two resources in the MX Platform API that, when used together, give end users more control over organizing their transactions.

A tag is a custom label that can be applied to a transaction.

After you create a tag, use it for tagging. This means you should actually apply the tag to a particular transaction.

Together, they're a powerful tool for personalization, customization, and money management.

For a guide on creating a tag and then applying it to a specific transaction with a tagging, see [Custom Tags and Taggings](docs.mx.com/products/experience/pfm/integration-guides/personalization/).

```java
TaggingsApi taggingsApi = client.getTaggingsApi();
```

## Class Name

`TaggingsApi`

## Methods

* [List Taggings](../../doc/controllers/taggings.md#list-taggings)
* [Create Tagging](../../doc/controllers/taggings.md#create-tagging)
* [Delete Tagging](../../doc/controllers/taggings.md#delete-tagging)
* [Read Tagging](../../doc/controllers/taggings.md#read-tagging)
* [Update Tagging](../../doc/controllers/taggings.md#update-tagging)


# List Taggings

Use this endpoint to retrieve a list of all the taggings associated with a specific user.

```java
CompletableFuture<ApiResponse<TaggingsResponseBody>> listTaggingsAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TaggingsResponseBody`](../../doc/models/taggings-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

taggingsApi.listTaggingsAsync(acceptVersion, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Tagging

Use this endpoint to create a new association between a tag and a particular transaction, according to their unique GUIDs.

```java
CompletableFuture<ApiResponse<TaggingResponseBody>> createTaggingAsync(
    final String acceptVersion,
    final String userGuid,
    final TaggingCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TaggingCreateRequestBody`](../../doc/models/tagging-create-request-body.md) | Body, Required | Tagging object to be created with required parameters (tag_guid and transaction_guid) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TaggingResponseBody`](../../doc/models/tagging-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
TaggingCreateRequestBody body = new TaggingCreateRequestBody.Builder()
    .build();

taggingsApi.createTaggingAsync(acceptVersion, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Tagging

Use this endpoint to delete a tagging according to its unique GUID. If successful, the API will respond with an empty body and a status of 204 NO Content.

```java
CompletableFuture<ApiResponse<Void>> deleteTaggingAsync(
    final String acceptVersion,
    final String taggingGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `taggingGuid` | `String` | Template, Required | The unique id for a `tagging`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`void`

## Example Usage

```java
String acceptVersion = "v20250224";
String taggingGuid = "TGN-007f5486-17e1-45fc-8b87-8f03984430fe";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

taggingsApi.deleteTaggingAsync(acceptVersion, taggingGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Tagging

Use this endpoint to read the attributes of a `tagging` according to its unique GUID.

```java
CompletableFuture<ApiResponse<TaggingResponseBody>> readTaggingAsync(
    final String acceptVersion,
    final String taggingGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `taggingGuid` | `String` | Template, Required | The unique id for a `tagging`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TaggingResponseBody`](../../doc/models/tagging-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String taggingGuid = "TGN-007f5486-17e1-45fc-8b87-8f03984430fe";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

taggingsApi.readTaggingAsync(acceptVersion, taggingGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Tagging

Use this endpoint to update a tagging.

```java
CompletableFuture<ApiResponse<TaggingResponseBody>> updateTaggingAsync(
    final String acceptVersion,
    final String taggingGuid,
    final String userGuid,
    final TaggingUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `taggingGuid` | `String` | Template, Required | The unique id for a `tagging`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TaggingUpdateRequestBody`](../../doc/models/tagging-update-request-body.md) | Body, Required | Tagging object to be updated with required parameter (tag_guid) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TaggingResponseBody`](../../doc/models/tagging-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String taggingGuid = "TGN-007f5486-17e1-45fc-8b87-8f03984430fe";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
TaggingUpdateRequestBody body = new TaggingUpdateRequestBody.Builder()
    .build();

taggingsApi.updateTaggingAsync(acceptVersion, taggingGuid, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

