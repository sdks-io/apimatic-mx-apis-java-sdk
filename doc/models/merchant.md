
# Merchant

*This model accepts additional fields of type Object.*

## Structure

`Merchant`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Optional | The name of the merchant. | String getName() | setName(String name) |
| `Guid` | `String` | Optional | - | String getGuid() | setGuid(String guid) |
| `LogoUrl` | `String` | Optional | The URL for a 100px X 100px logo for the merchant. | String getLogoUrl() | setLogoUrl(String logoUrl) |
| `WebsiteUrl` | `String` | Optional | URL to the merchant's website. | String getWebsiteUrl() | setWebsiteUrl(String websiteUrl) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "name": "MX",
  "guid": "MCH-0c25f895-393c-42a4-9c18-95a0b26d4d84",
  "logo_url": "https://content.mx.com/logos/merchants/MCH-0c25f895-393c-42a4-9c18-95a0b26d4d84.png",
  "website_url": "https://www.example.com",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

