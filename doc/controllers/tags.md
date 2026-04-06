# Tags

Tags and taggings are two resources in the MX Platform API that, when used together, give end users more control over organizing their transactions.

A tag is a custom label that can be applied to a transaction.

After you create a tag, use it for tagging. This means you should actually apply the tag to a particular transaction.

Together, they're a powerful tool for personalization, customization, and money management.

For a guide on creating a tag and then applying it to a specific transaction with a tagging, see [Custom Tags and Taggings](docs.mx.com/products/experience/pfm/integration-guides/personalization/).

```java
TagsApi tagsApi = client.getTagsApi();
```

## Class Name

`TagsApi`

## Methods

* [List Tags](../../doc/controllers/tags.md#list-tags)
* [Create Tag](../../doc/controllers/tags.md#create-tag)
* [Delete Tag](../../doc/controllers/tags.md#delete-tag)
* [Read Tag](../../doc/controllers/tags.md#read-tag)
* [Update Tag](../../doc/controllers/tags.md#update-tag)


# List Tags

Use this endpoint to list all tags associated with the specified `user`. Each user includes the `Business` tag by default.

```java
CompletableFuture<ApiResponse<TagsResponseBody>> listTagsAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TagsResponseBody`](../../doc/models/tags-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
Integer page = 1;
Integer recordsPerPage = 10;

tagsApi.listTagsAsync(acceptVersion, userGuid, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Tag

Use this endpoint to create a new custom tag.

```java
CompletableFuture<ApiResponse<TagResponseBody>> createTagAsync(
    final String acceptVersion,
    final String userGuid,
    final TagCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TagCreateRequestBody`](../../doc/models/tag-create-request-body.md) | Body, Required | Tag object to be created with required parameters (tag_guid) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TagResponseBody`](../../doc/models/tag-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
TagCreateRequestBody body = new TagCreateRequestBody.Builder()
    .build();

tagsApi.createTagAsync(acceptVersion, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Tag

Use this endpoint to permanently delete a specific tag based on its unique GUID. If successful, the API will respond with status of `204 No Content`.

```java
CompletableFuture<ApiResponse<Void>> deleteTagAsync(
    final String acceptVersion,
    final String tagGuid,
    final String accept,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `tagGuid` | `String` | Template, Required | The unique id for a `tag`. |
| `accept` | `String` | Header, Required | Specifies the media type expected in the response. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`void`

## Example Usage

```java
String acceptVersion = "v20250224";
String tagGuid = "TAG-aef36e72-6294-4c38-844d-e573e80aed52";
String accept = "application/json";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

tagsApi.deleteTagAsync(acceptVersion, tagGuid, accept, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Tag

Use this endpoint to read the attributes of a particular tag according to its unique GUID.

```java
CompletableFuture<ApiResponse<TagResponseBody>> readTagAsync(
    final String acceptVersion,
    final String tagGuid,
    final String userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `tagGuid` | `String` | Template, Required | The unique id for a `tag`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TagResponseBody`](../../doc/models/tag-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String tagGuid = "TAG-aef36e72-6294-4c38-844d-e573e80aed52";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";

tagsApi.readTagAsync(acceptVersion, tagGuid, userGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Tag

Use this endpoint to update the name of a specific tag according to its unique GUID.

```java
CompletableFuture<ApiResponse<TagResponseBody>> updateTagAsync(
    final String acceptVersion,
    final String tagGuid,
    final String userGuid,
    final TagUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `tagGuid` | `String` | Template, Required | The unique id for a `tag`. |
| `userGuid` | `String` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TagUpdateRequestBody`](../../doc/models/tag-update-request-body.md) | Body, Required | Tag object to be updated with required parameter (tag_guid) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TagResponseBody`](../../doc/models/tag-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String tagGuid = "TAG-aef36e72-6294-4c38-844d-e573e80aed52";
String userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
TagUpdateRequestBody body = new TagUpdateRequestBody.Builder()
    .build();

tagsApi.updateTagAsync(acceptVersion, tagGuid, userGuid, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

