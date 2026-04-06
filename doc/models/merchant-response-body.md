
# Merchant Response Body

*This model accepts additional fields of type Object.*

## Structure

`MerchantResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Merchant` | [`MerchantResponse`](../../doc/models/merchant-response.md) | Optional | - | MerchantResponse getMerchant() | setMerchant(MerchantResponse merchant) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "merchant": {
    "created_at": "created_at2",
    "guid": "guid8",
    "logo_url": "logo_url6",
    "name": "name4",
    "updated_at": "updated_at0",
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

