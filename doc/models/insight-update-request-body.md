
# Insight Update Request Body

*This model accepts additional fields of type Object.*

## Structure

`InsightUpdateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Insight` | [`InsightUpdateRequest`](../../doc/models/insight-update-request.md) | Optional | - | InsightUpdateRequest getInsight() | setInsight(InsightUpdateRequest insight) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "insight": {
    "has_been_displayed": false,
    "is_dismissed": false,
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

