
# Member Create Request Body

*This model accepts additional fields of type Object.*

## Structure

`MemberCreateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ClientRedirectUrl` | `String` | Optional | This determines the redirect destination at the end of OAuth when used with `is_mobile_webview: true` or `oauth_referral_source: 'APP'`. | String getClientRedirectUrl() | setClientRedirectUrl(String clientRedirectUrl) |
| `DataRequest` | [`DataRequest`](../../doc/models/data-request.md) | Optional | Contains a products array that specifies the products you want to aggregate. | DataRequest getDataRequest() | setDataRequest(DataRequest dataRequest) |
| `EnableApp2App` | `Boolean` | Optional | This indicates whether OAuth app2app behavior is enabled for institutions that support it. Defaults to `true`. When set to `false`, any `oauth_window_uri` generated will **not** direct the end user to the institution's mobile application. This setting is not persistent. This setting currently only affects Chase institutions. | Boolean getEnableApp2App() | setEnableApp2App(Boolean enableApp2App) |
| `Member` | [`MemberCreateRequest`](../../doc/models/member-create-request.md) | Optional | - | MemberCreateRequest getMember() | setMember(MemberCreateRequest member) |
| `ReferralSource` | `String` | Optional | - | String getReferralSource() | setReferralSource(String referralSource) |
| `UiMessageWebviewUrlScheme` | `String` | Optional | A client-defined scheme used in OAuth redirects in WebViews. Defaults to `mx`. | String getUiMessageWebviewUrlScheme() | setUiMessageWebviewUrlScheme(String uiMessageWebviewUrlScheme) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "client_redirect_url": "https://{yoursite.com}",
  "enable_app2app": false,
  "referral_source": "APP",
  "data_request": {
    "products": [
      "identity_verification"
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "member": {
    "background_aggregation_is_disabled": false,
    "credentials": [
      {
        "guid": "guid0",
        "value": "value8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "guid": "guid0",
        "value": "value8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "id": "id6",
    "institution_code": "institution_code0",
    "is_oauth": false,
    "metadata": "metadata0",
    "use_cases": [
      "MONEY_MOVEMENT"
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

