
# Merchant Response

*This model accepts additional fields of type Object.*

## Structure

`MerchantResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CreatedAt` | `String` | Optional | The date and time the merchant was created, represented in ISO 8601 format with a timestamp. | String getCreatedAt() | setCreatedAt(String createdAt) |
| `Guid` | `String` | Optional | The unique identifier for the merchant. Defined by MX. | String getGuid() | setGuid(String guid) |
| `LogoUrl` | `String` | Optional | The URL for a 100px X 100px logo for the merchant. | String getLogoUrl() | setLogoUrl(String logoUrl) |
| `Name` | `String` | Optional | The name of the merchant. | String getName() | setName(String name) |
| `UpdatedAt` | `String` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. | String getUpdatedAt() | setUpdatedAt(String updatedAt) |
| `WebsiteUrl` | `String` | Optional | URL to the merchant's website. | String getWebsiteUrl() | setWebsiteUrl(String websiteUrl) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "created_at": "02/13/2025 18:08:00",
  "guid": "MCH-7ed79542-884d-2b1b-dd74-501c5cc9d25b",
  "logo_url": "https://s3.amazonaws.com/MD_Assets/merchant_logos/comcast.png",
  "name": "Comcast",
  "updated_at": "02/13/2025 18:09:00",
  "website_url": "https://www.example.com",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

