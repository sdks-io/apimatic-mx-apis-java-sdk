
# Widget Response Body

*This model accepts additional fields of type Object.*

## Structure

`WidgetResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `WidgetUrl` | [`WidgetResponse`](../../doc/models/widget-response.md) | Optional | - | WidgetResponse getWidgetUrl() | setWidgetUrl(WidgetResponse widgetUrl) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "widget_url": {
    "type": "trends_widget",
    "url": "url6",
    "user_id": "user_id0",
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

