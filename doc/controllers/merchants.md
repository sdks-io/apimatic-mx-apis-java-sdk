# Merchants

Merchants are representations of a transaction’s origin. For example, if you buy a coffee at Starbucks, the transaction merchant will be `Starbucks`.

Use the `merchant_guid` and a `merchant_location_guidon` any `transaction` object to access Merchant endpoints for details like the merchant’s name, logo URL, website, street address, and more.

```java
MerchantsApi merchantsApi = client.getMerchantsApi();
```

## Class Name

`MerchantsApi`

## Methods

* [Read Merchant Location](../../doc/controllers/merchants.md#read-merchant-location)
* [List Merchants](../../doc/controllers/merchants.md#list-merchants)
* [Read Merchant](../../doc/controllers/merchants.md#read-merchant)


# Read Merchant Location

This endpoint returns the specified `merchant_location` resource. The `merchant_location_guid` can be found on `transaction` objects.

```java
CompletableFuture<ApiResponse<MerchantLocationResponseBody>> readMerchantLocationAsync(
    final String acceptVersion,
    final String merchantLocationGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `merchantLocationGuid` | `String` | Template, Required | The unique id for a `merchant_location`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MerchantLocationResponseBody`](../../doc/models/merchant-location-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String merchantLocationGuid = "MCH-09466f0a-fb58-9d1a-bae2-2af0afbea621";

merchantsApi.readMerchantLocationAsync(acceptVersion, merchantLocationGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Merchants

This endpoint returns a paginated list of all the merchants in the MX system.

```java
CompletableFuture<ApiResponse<MerchantsResponseBody>> listMerchantsAsync(
    final String acceptVersion,
    final String name,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `name` | `String` | Query, Optional | This will list only merchants in which the appended string appears. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MerchantsResponseBody`](../../doc/models/merchants-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String name = "Comcast";
Integer page = 1;
Integer recordsPerPage = 10;

merchantsApi.listMerchantsAsync(acceptVersion, name, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Merchant

Returns information about a particular merchant, such as a logo, name, and website.

```java
CompletableFuture<ApiResponse<MerchantResponseBody>> readMerchantAsync(
    final String acceptVersion,
    final String merchantGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `merchantGuid` | `String` | Template, Required | The unique id for a `merchant`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MerchantResponseBody`](../../doc/models/merchant-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String merchantGuid = "MCH-7ed79542-884d-2b1b-dd74-501c5cc9d25b";

merchantsApi.readMerchantAsync(acceptVersion, merchantGuid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

