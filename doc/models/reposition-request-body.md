
# Reposition Request Body

*This model accepts additional fields of type Object.*

## Structure

`RepositionRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Goals` | [`List<RepositionRequest>`](../../doc/models/reposition-request.md) | Optional | - | List<RepositionRequest> getGoals() | setGoals(List<RepositionRequest> goals) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "goals": [
    {
      "guid": "guid4",
      "position": 184,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

