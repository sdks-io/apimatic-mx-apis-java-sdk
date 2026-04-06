
# Category Create Request Body

*This model accepts additional fields of type Object.*

## Structure

`CategoryCreateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Category` | [`CategoryCreateRequest`](../../doc/models/category-create-request.md) | Optional | - | CategoryCreateRequest getCategory() | setCategory(CategoryCreateRequest category) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "category": {
    "metadata": "metadata4",
    "name": "name2",
    "parent_guid": "parent_guid0",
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

