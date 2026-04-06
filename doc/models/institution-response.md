
# Institution Response

*This model accepts additional fields of type Object.*

## Structure

`InstitutionResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | `String` | Optional | The code identifying a financial institution. | String getCode() | setCode(String code) |
| `CreatedAt` | `String` | Optional | The date and time the institution was created, represented in ISO 8601 format with a timestamp. | String getCreatedAt() | setCreatedAt(String createdAt) |
| `ForgotPasswordUrl` | `String` | Optional | URL for the forgot password page of the institution. | String getForgotPasswordUrl() | setForgotPasswordUrl(String forgotPasswordUrl) |
| `ForgotUsernameUrl` | `String` | Optional | URL for the forgot username page of the institution. | String getForgotUsernameUrl() | setForgotUsernameUrl(String forgotUsernameUrl) |
| `Guid` | `String` | Optional | The unique identifier for the institution. Defined by MX. | String getGuid() | setGuid(String guid) |
| `InstructionalText` | `String` | Optional | Render this text when end users are asked for their credentials, as it helps end users provide the correct credentials when creating a new member. May contain `<a></a>` tags to link to explanatory material. | String getInstructionalText() | setInstructionalText(String instructionalText) |
| `InstructionalTextSteps` | `List<String>` | Optional | An array of instructional steps that may contain html elements. | List<String> getInstructionalTextSteps() | setInstructionalTextSteps(List<String> instructionalTextSteps) |
| `IsDisabledByClient` | `Boolean` | Optional | Indicates whether the institution is disabled by the client. | Boolean getIsDisabledByClient() | setIsDisabledByClient(Boolean isDisabledByClient) |
| `IsHidden` | `Boolean` | Optional | If the institution is available for creating new member connections, this field will be `false`. Otherwise, this field will be `true`. | Boolean getIsHidden() | setIsHidden(Boolean isHidden) |
| `IsoCountryCode` | [`IsoCountryCode`](../../doc/models/iso-country-code.md) | Optional | The ISO country code associated with the institution. | IsoCountryCode getIsoCountryCode() | setIsoCountryCode(IsoCountryCode isoCountryCode) |
| `MediumLogoUrl` | `String` | Optional | The URL for a 100px X 100px logo for each `institution`. A generic logo is returned for institutions that don't have one. | String getMediumLogoUrl() | setMediumLogoUrl(String mediumLogoUrl) |
| `Name` | `String` | Optional | The name of the institution. | String getName() | setName(String name) |
| `SmallLogoUrl` | `String` | Optional | The URL for a 50px X 50px logo for each `institution`. A generic logo is returned for institutions that don't have one. | String getSmallLogoUrl() | setSmallLogoUrl(String smallLogoUrl) |
| `SupportedProducts` | [`List<SupportedProduct>`](../../doc/models/supported-product.md) | Optional | - | List<SupportedProduct> getSupportedProducts() | setSupportedProducts(List<SupportedProduct> supportedProducts) |
| `SupportsOauth` | `Boolean` | Optional | If true, this indicates that the institution supports OAuth and that you have been properly registered for OAuth with that institution. | Boolean getSupportsOauth() | setSupportsOauth(Boolean supportsOauth) |
| `SupportsTaxDocument` | `Boolean` | Optional | This indicates whether the institution supports tax documents. | Boolean getSupportsTaxDocument() | setSupportsTaxDocument(Boolean supportsTaxDocument) |
| `TroubleSigningInUrl` | `String` | Optional | The URL of the institution for helping users troubleshoot any other sign-in issue. | String getTroubleSigningInUrl() | setTroubleSigningInUrl(String troubleSigningInUrl) |
| `Url` | `String` | Optional | The URL for an institution's website. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "code": "mxbank",
  "created_at": "02/13/2025 18:08:00",
  "forgot_password_url": "https://example.url.mxbank.com/forgot-password",
  "forgot_username_url": "https://example.url.mxbank.com/forgot-username",
  "guid": "INS-1572a04c-912b-59bf-5841-332c7dfafaef",
  "instructional_text": "Some instructional text <a href=\"https://example.url.mxbank.com/instructions\" id=\"instructional_text\">for end users</a>.",
  "instructional_text_steps": [
    "Step 1: Do this.",
    "Step 2: Do that."
  ],
  "is_disabled_by_client": false,
  "is_hidden": true,
  "iso_country_code": "US",
  "medium_logo_url": "https://content.moneydesktop.com/storage/MD_Assets/Ipad%20Logos/100x100/default_100x100.png",
  "name": "MX Bank",
  "small_logo_url": "https://content.moneydesktop.com/storage/MD_Assets/Ipad%20Logos/50x50/default_50x50.png",
  "supports_oauth": true,
  "supports_tax_document": true,
  "trouble_signing_in_url": "https://example.url.mxbank.com/login-trouble",
  "url": "https://www.mxbank.com",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

