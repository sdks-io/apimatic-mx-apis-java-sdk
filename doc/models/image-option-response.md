
# Image Option Response

*This model accepts additional fields of type Object.*

## Structure

`ImageOptionResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DataUri` | `String` | Optional | - | String getDataUri() | setDataUri(String dataUri) |
| `Guid` | `String` | Optional | - | String getGuid() | setGuid(String guid) |
| `Label` | `String` | Optional | - | String getLabel() | setLabel(String label) |
| `Value` | `String` | Optional | - | String getValue() | setValue(String value) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "data_uri": "data:image/png;base64,iVBORw0KGgoAAAANSUh ... more image data ...",
  "guid": "CRD-ce76d2e3-86bd-ec4a-ec52-eb53b5194bf5",
  "label": "IMAGE_1",
  "value": "image_data",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

