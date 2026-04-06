
# Getting Started with MX Platform API

## Introduction

The MX Platform API is a powerful, fully-featured API designed to make aggregating and enhancing financial data easy and reliable. It can seamlessly connect your app or website to tens of thousands of financial institutions.

### What's Changed?

Several endpoints, headers, and fields changed in `v20250224`. For more on breaking changes, refer to our [versioning](/api-reference/platform-api/overview/versioning#v20250224) and [migration](/api-reference/platform-api/overview/migration) guides.

### Version Header

Versions are set in the `Accept-Version` header of API requests. Version numbers correspond with the date associated with that version.  The example below uses the version `v20250224`.

```
-H 'Accept: application/json'
-H 'Accept-Version: v20250224'
```

---


## Install the Package

Install the SDK by adding the following dependency in your project's pom.xml file:

```xml
<dependency>
  <groupId>io.sdks</groupId>
  <artifactId>apimatic-mx-apis-sdk</artifactId>
  <version>0.0.1</version>
</dependency>
```

You can also view the package at:
https://central.sonatype.com/artifact/io.sdks/apimatic-mx-apis-sdk/0.0.1

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |
| basicAuthCredentials | [`BasicAuthCredentials`](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/auth/basic-authentication.md) | The Credentials Setter for Basic Authentication |
| bearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

```java
import com.mx.intapi.Environment;
import com.mx.intapi.MxPlatformApiClient;
import com.mx.intapi.authentication.BasicAuthModel;
import com.mx.intapi.authentication.BearerAuthModel;
import com.mx.intapi.exceptions.ApiException;
import com.mx.intapi.http.response.ApiResponse;
import org.slf4j.event.Level;

public class Program {
    public static void main(String[] args) {
        MxPlatformApiClient client = new MxPlatformApiClient.Builder()
            .loggingConfig(builder -> builder
                    .level(Level.DEBUG)
                    .requestConfig(logConfigBuilder -> logConfigBuilder.body(true))
                    .responseConfig(logConfigBuilder -> logConfigBuilder.headers(true)))
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .basicAuthCredentials(new BasicAuthModel.Builder(
                    "Username",
                    "Password"
                )
                .build())
            .bearerAuthCredentials(new BearerAuthModel.Builder(
                    "AccessToken"
                )
                .build())
            .environment(Environment.PRODUCTION)
            .build();

    }
}
```

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** |
| ENVIRONMENT2 | - |

## Authorization

This API uses the following authentication schemes.

* [`basicAuth (Basic Authentication)`](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/auth/basic-authentication.md)
* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Achreturn](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/achreturn.md)
* [Investmentholdings](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/investmentholdings.md)
* [Monthlycashflowprofile](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/monthlycashflowprofile.md)
* [Processortoken](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/processortoken.md)
* [Spendingplan](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/spendingplan.md)
* [Transactionrules](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/transactionrules.md)
* [Verifiablecredentials](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/verifiablecredentials.md)
* [Manageddata Deprecated](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/manageddata-deprecated.md)
* [Accounts](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/accounts.md)
* [Budgets](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/budgets.md)
* [Categories](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/categories.md)
* [Goals](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/goals.md)
* [Insights](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/insights.md)
* [Institutions](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/institutions.md)
* [Members](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/members.md)
* [Merchants](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/merchants.md)
* [Microdeposits](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/microdeposits.md)
* [Notifications](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/notifications.md)
* [Rewards](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/rewards.md)
* [Statements](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/statements.md)
* [Taggings](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/taggings.md)
* [Tags](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/tags.md)
* [Transactions](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/transactions.md)
* [Users](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/users.md)
* [Widgets](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/widgets.md)
* [Jobs](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/controllers/jobs.md)

## SDK Infrastructure

### Configuration

* [ApiLoggingConfiguration](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/api-logging-configuration.md)
* [ApiLoggingConfiguration.Builder](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/api-logging-configuration-builder.md)
* [ApiRequestLoggingConfiguration.Builder](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/api-request-logging-configuration-builder.md)
* [ApiResponseLoggingConfiguration.Builder](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/api-response-logging-configuration-builder.md)
* [Configuration Interface](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/configuration-interface.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/http-client-configuration.md)
* [HttpClientConfiguration.Builder](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/http-client-configuration-builder.md)
* [HttpProxyConfiguration](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/http-proxy-configuration.md)
* [HttpProxyConfiguration.Builder](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/http-proxy-configuration-builder.md)

### HTTP

* [Headers](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/headers.md)
* [HttpCallback Interface](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/http-callback-interface.md)
* [HttpContext](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/http-context.md)
* [HttpBodyRequest](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/http-body-request.md)
* [HttpRequest](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/api-exception.md)
* [ApiResponse](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/api-helper.md)
* [FileWrapper](https://www.github.com/sdks-io/apimatic-mx-apis-java-sdk/tree/0.0.1/doc/file-wrapper.md)

