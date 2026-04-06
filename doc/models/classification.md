
# Classification

*This model accepts additional fields of type Object.*

## Structure

`Classification`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ParentClass` | [`ParentClass`](../../doc/models/parent-class.md) | Optional | - | ParentClass getParentClass() | setParentClass(ParentClass parentClass) |
| `Guid` | `String` | Optional | - | String getGuid() | setGuid(String guid) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "parent_class": "Deposit",
  "guid": "MNC-3ad50f86-60d0-4545-a1f9-e66c2ac40f69",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

