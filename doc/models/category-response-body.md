
# Category Response Body

*This model accepts additional fields of type Object.*

## Structure

`CategoryResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Category` | [`CategoryResponse`](../../doc/models/category-response.md) | Optional | - | CategoryResponse getCategory() | setCategory(CategoryResponse category) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "category": {
    "created_at": "created_at0",
    "guid": "guid6",
    "is_default": false,
    "is_income": false,
    "metadata": "metadata4",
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

