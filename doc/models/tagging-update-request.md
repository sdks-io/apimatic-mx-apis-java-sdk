
# Tagging Update Request

*This model accepts additional fields of type Object.*

## Structure

`TaggingUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TagGuid` | `String` | Required | The unique identifier for the tagging. | String getTagGuid() | setTagGuid(String tagGuid) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "tag_guid": "TAG-40faf068-abb4-405c-8f6a-e883ed541fff",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

