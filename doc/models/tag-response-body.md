
# Tag Response Body

*This model accepts additional fields of type Object.*

## Structure

`TagResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Tag` | [`TagResponse`](../../doc/models/tag-response.md) | Optional | - | TagResponse getTag() | setTag(TagResponse tag) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "tag": {
    "guid": "guid0",
    "name": "name6",
    "user_guid": "user_guid8",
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

