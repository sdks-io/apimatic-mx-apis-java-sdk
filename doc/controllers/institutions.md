# Institutions

Institutions represent a financial institution.

A single real-world financial institution may have several `institution` objects on the MX platform.

For example, the mortgage division of a financial institution might use a separate system than its everyday banking division, which is different from its credit card division.

For more info, see [Institutions Overview](docs.mx.com/api-reference/reference/institutions).

```java
InstitutionsApi institutionsApi = client.getInstitutionsApi();
```

## Class Name

`InstitutionsApi`

## Methods

* [List Institutions](../../doc/controllers/institutions.md#list-institutions)
* [List Favorite Institutions](../../doc/controllers/institutions.md#list-favorite-institutions)
* [Read Institution](../../doc/controllers/institutions.md#read-institution)
* [List Institution Credentials](../../doc/controllers/institutions.md#list-institution-credentials)


# List Institutions

Lists financial institutions available through the MX platform. This endpoint has been updated in `v20250224` to enhance search and filtering capabilities based on the products supported by each institution.

```java
CompletableFuture<ApiResponse<InstitutionsResponseBody>> listInstitutionsAsync(
    final String acceptVersion,
    final String name,
    final List<String> isoCountryCode,
    final Integer page,
    final Integer recordsPerPage,
    final List<SupportedProduct1> supportedProducts)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `name` | `String` | Query, Optional | This will list only institutions in which the appended string appears. |
| `isoCountryCode` | `List<String>` | Query, Optional | An array of strings that filters institutions in the widget by the specified country code. Acceptable codes include `US`, `CA`, and `MX` (Mexico). |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `supportedProducts` | [`List<SupportedProduct1>`](../../doc/models/supported-product-1.md) | Query, Optional | Filters institutions that support specific products. Values may include account_verification, identity_verification, transactions, transaction_history, statements, investments.<br><br>For example, institutions that support account_verification and statements, `?supported_products[]=account_verification&supported_products[]=statements`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`InstitutionsResponseBody`](../../doc/models/institutions-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String name = "mxbank";
List<String> isoCountryCode = Arrays.asList(
    "US",
    "CA"
);

Integer page = 1;
Integer recordsPerPage = 10;
List<SupportedProduct1> supportedProducts = Arrays.asList(
    SupportedProduct1.ACCOUNT_VERIFICATION,
    SupportedProduct1.STATEMENTS
);

institutionsApi.listInstitutionsAsync(acceptVersion, name, isoCountryCode, page, recordsPerPage, supportedProducts).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Favorite Institutions

This endpoint returns a paginated list containing institutions that have been set as favorites, sorted by popularity. Please contact MX to set a list of favorites.

```java
CompletableFuture<ApiResponse<InstitutionsResponseBody>> listFavoriteInstitutionsAsync(
    final List<String> isoCountryCode,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `isoCountryCode` | `List<String>` | Query, Optional | An array of strings that filters institutions in the widget by the specified country code. Acceptable codes include `US`, `CA`, and `MX` (Mexico). |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`InstitutionsResponseBody`](../../doc/models/institutions-response-body.md).

## Example Usage

```java
List<String> isoCountryCode = Arrays.asList(
    "US",
    "CA"
);

Integer page = 1;
Integer recordsPerPage = 10;

institutionsApi.listFavoriteInstitutionsAsync(isoCountryCode, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Read Institution

This endpoint returns information about the institution specified by `institution_code`. The `v20250224` update enhances the granularity of the information provided about the services and products supported by the institution.

```java
CompletableFuture<ApiResponse<InstitutionResponseBody>> readInstitutionAsync(
    final String acceptVersion,
    final String institutionCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `institutionCode` | `String` | Template, Required | A unique identifier for each institution, defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`InstitutionResponseBody`](../../doc/models/institution-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String institutionCode = "mxbank";

institutionsApi.readInstitutionAsync(acceptVersion, institutionCode).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Institution Credentials

Use this endpoint to see which credentials will be needed to create a member for a specific institution.

Passing an invalid `institution_identifier` returns a `404`.

```java
CompletableFuture<ApiResponse<CredentialsResponseBody>> listInstitutionCredentialsAsync(
    final String acceptVersion,
    final String institutionIdentifier,
    final Integer page,
    final Integer recordsPerPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `String` | Header, Required | MX Platform API version. |
| `institutionIdentifier` | `String` | Template, Required | The identifier for the institution. For this identifier, use either the `institution_code` or the institution `guid`. |
| `page` | `Integer` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `Integer` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CredentialsResponseBody`](../../doc/models/credentials-response-body.md).

## Example Usage

```java
String acceptVersion = "v20250224";
String institutionIdentifier = "mxbank";
Integer page = 1;
Integer recordsPerPage = 10;

institutionsApi.listInstitutionCredentialsAsync(acceptVersion, institutionIdentifier, page, recordsPerPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

