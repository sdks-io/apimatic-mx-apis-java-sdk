
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](../doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |
| basicAuthCredentials | [`BasicAuthCredentials`](auth/basic-authentication.md) | The Credentials Setter for Basic Authentication |
| bearerAuthCredentials | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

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

## MX Platform APIClient Class

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

### Apis

| Name | Description | Return Type |
|  --- | --- | --- |
| `getAccountsApi()` | Provides access to Accounts controller. | `AccountsApi` |
| `getAchreturnApi()` | Provides access to Achreturn controller. | `AchreturnApi` |
| `getBudgetsApi()` | Provides access to Budgets controller. | `BudgetsApi` |
| `getCategoriesApi()` | Provides access to Categories controller. | `CategoriesApi` |
| `getGoalsApi()` | Provides access to Goals controller. | `GoalsApi` |
| `getInsightsApi()` | Provides access to Insights controller. | `InsightsApi` |
| `getInstitutionsApi()` | Provides access to Institutions controller. | `InstitutionsApi` |
| `getInvestmentholdingsApi()` | Provides access to Investmentholdings controller. | `InvestmentholdingsApi` |
| `getMembersApi()` | Provides access to Members controller. | `MembersApi` |
| `getMerchantsApi()` | Provides access to Merchants controller. | `MerchantsApi` |
| `getMicrodepositsApi()` | Provides access to Microdeposits controller. | `MicrodepositsApi` |
| `getMonthlycashflowprofileApi()` | Provides access to Monthlycashflowprofile controller. | `MonthlycashflowprofileApi` |
| `getNotificationsApi()` | Provides access to Notifications controller. | `NotificationsApi` |
| `getProcessortokenApi()` | Provides access to Processortoken controller. | `ProcessortokenApi` |
| `getRewardsApi()` | Provides access to Rewards controller. | `RewardsApi` |
| `getSpendingplanApi()` | Provides access to Spendingplan controller. | `SpendingplanApi` |
| `getStatementsApi()` | Provides access to Statements controller. | `StatementsApi` |
| `getTaggingsApi()` | Provides access to Taggings controller. | `TaggingsApi` |
| `getTagsApi()` | Provides access to Tags controller. | `TagsApi` |
| `getTransactionrulesApi()` | Provides access to Transactionrules controller. | `TransactionrulesApi` |
| `getTransactionsApi()` | Provides access to Transactions controller. | `TransactionsApi` |
| `getUsersApi()` | Provides access to Users controller. | `UsersApi` |
| `getVerifiablecredentialsApi()` | Provides access to Verifiablecredentials controller. | `VerifiablecredentialsApi` |
| `getWidgetsApi()` | Provides access to Widgets controller. | `WidgetsApi` |
| `getManageddataDeprecatedApi()` | Provides access to ManageddataDeprecated controller. | `ManageddataDeprecatedApi` |
| `getJobsApi()` | Provides access to Jobs controller. | `JobsApi` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getLoggingConfig()` | Logging Configuration instance. | [`ReadonlyLoggingConfiguration`](../doc/api-logging-configuration.md) |
| `getBasicAuthCredentials()` | The credentials to use with BasicAuth. | [`BasicAuthCredentials`](auth/basic-authentication.md) |
| `getBearerAuthCredentials()` | The credentials to use with BearerAuth. | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

