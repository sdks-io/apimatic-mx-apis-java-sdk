
# Category Create Request

*This model accepts additional fields of type Object.*

## Structure

`CategoryCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Metadata` | `String` | Optional | Additional information you can store on the `category`. | String getMetadata() | setMetadata(String metadata) |
| `Name` | `String` | Required | The name of the category. | String getName() | setName(String name) |
| `ParentGuid` | `String` | Required | The unique identifier for the parent category. | String getParentGuid() | setParentGuid(String parentGuid) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "metadata": "some metadata",
  "name": "Online Shopping",
  "parent_guid": "CAT-aad51b46-d6f7-3da5-fd6e-492328b3023f",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

