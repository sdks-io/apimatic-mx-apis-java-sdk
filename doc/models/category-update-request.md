
# Category Update Request

*This model accepts additional fields of type Object.*

## Structure

`CategoryUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Metadata` | `String` | Optional | Additional information you can store on the `category`. | String getMetadata() | setMetadata(String metadata) |
| `Name` | `String` | Optional | The name of the category. | String getName() | setName(String name) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "metadata": "some metadata",
  "name": "Web shopping",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

