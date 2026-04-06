
# Tagging Create Request Body

*This model accepts additional fields of type Object.*

## Structure

`TaggingCreateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Tagging` | [`TaggingCreateRequest`](../../doc/models/tagging-create-request.md) | Optional | - | TaggingCreateRequest getTagging() | setTagging(TaggingCreateRequest tagging) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "tagging": {
    "tag_guid": "tag_guid0",
    "transaction_guid": "transaction_guid2",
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

