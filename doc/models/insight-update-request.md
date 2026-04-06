
# Insight Update Request

*This model accepts additional fields of type Object.*

## Structure

`InsightUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `HasBeenDisplayed` | `Boolean` | Optional | Indicates whether the insight has been shown to the end user. | Boolean getHasBeenDisplayed() | setHasBeenDisplayed(Boolean hasBeenDisplayed) |
| `IsDismissed` | `Boolean` | Optional | Indicates whether the insight has been dismissed by the user. | Boolean getIsDismissed() | setIsDismissed(Boolean isDismissed) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "has_been_displayed": false,
  "is_dismissed": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

