
# Users Widget Urls Request

*This model accepts additional fields of type Object.*

## Structure

`UsersWidgetUrlsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `WidgetUrl` | [`WidgetRequest`](../../doc/models/widget-request.md) | Optional | - | WidgetRequest getWidgetUrl() | setWidgetUrl(WidgetRequest widgetUrl) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "widget_url": {
    "client_redirect_url": "client_redirect_url6",
    "color_scheme": "light",
    "current_institution_code": "current_institution_code4",
    "current_institution_guid": "current_institution_guid4",
    "current_member_guid": "current_member_guid6",
    "widget_type": "widget_type4",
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

