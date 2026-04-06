
# Merchant Location Response Body

*This model accepts additional fields of type Object.*

## Structure

`MerchantLocationResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantLocation` | [`MerchantLocationResponse`](../../doc/models/merchant-location-response.md) | Optional | - | MerchantLocationResponse getMerchantLocation() | setMerchantLocation(MerchantLocationResponse merchantLocation) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "merchant_location": {
    "city": "city6",
    "country": "country0",
    "created_at": "created_at4",
    "guid": "guid0",
    "latitude": 109.4,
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

