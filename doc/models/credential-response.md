
# Credential Response

*This model accepts additional fields of type Object.*

## Structure

`CredentialResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DisplayOrder` | `Integer` | Optional | - | Integer getDisplayOrder() | setDisplayOrder(Integer displayOrder) |
| `FieldName` | `String` | Optional | - | String getFieldName() | setFieldName(String fieldName) |
| `FieldType` | `String` | Optional | - | String getFieldType() | setFieldType(String fieldType) |
| `Guid` | `String` | Optional | - | String getGuid() | setGuid(String guid) |
| `Label` | `String` | Optional | - | String getLabel() | setLabel(String label) |
| `Type` | `String` | Optional | - | String getType() | setType(String type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "display_order": 1,
  "field_name": "LOGIN",
  "field_type": "TEXT",
  "guid": "CRD-1ec152cd-e628-e81a-e852-d1e7104624da",
  "label": "Username",
  "type": "TEXT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

