
# Style

Contains fields to customize the appearance of a widget.

*This model accepts additional fields of type Object.*

## Structure

`Style`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FontName` | `String` | Required | Sets the widget's font. Pass any Google font to change it. | String getFontName() | setFontName(String fontName) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "font_name": "Roboto",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

