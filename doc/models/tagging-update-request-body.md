
# Tagging Update Request Body

*This model accepts additional fields of type Object.*

## Structure

`TaggingUpdateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Tagging` | [`TaggingUpdateRequest`](../../doc/models/tagging-update-request.md) | Optional | - | TaggingUpdateRequest getTagging() | setTagging(TaggingUpdateRequest tagging) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "tagging": {
    "tag_guid": "tag_guid0",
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

