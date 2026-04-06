
# Challenge Response

*This model accepts additional fields of type Object.*

## Structure

`ChallengeResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FieldName` | `String` | Optional | - | String getFieldName() | setFieldName(String fieldName) |
| `Guid` | `String` | Optional | - | String getGuid() | setGuid(String guid) |
| `ImageData` | `String` | Optional | - | String getImageData() | setImageData(String imageData) |
| `ImageOptions` | [`List<ImageOptionResponse>`](../../doc/models/image-option-response.md) | Optional | - | List<ImageOptionResponse> getImageOptions() | setImageOptions(List<ImageOptionResponse> imageOptions) |
| `Label` | `String` | Optional | - | String getLabel() | setLabel(String label) |
| `Options` | [`List<OptionResponse>`](../../doc/models/option-response.md) | Optional | - | List<OptionResponse> getOptions() | setOptions(List<OptionResponse> options) |
| `Type` | `String` | Optional | - | String getType() | setType(String type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "field_name": "Who is this guy?",
  "guid": "CRD-ce76d2e3-86bd-ec4a-ec52-eb53b5194bf5",
  "image_data": "Who is this guy?",
  "label": "Who is this guy?",
  "type": "IMAGE_DATA",
  "image_options": [
    {
      "data_uri": "data_uri0",
      "guid": "guid6",
      "label": "label2",
      "value": "value4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "data_uri": "data_uri0",
      "guid": "guid6",
      "label": "label2",
      "value": "value4",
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

