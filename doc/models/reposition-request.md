
# Reposition Request

*This model accepts additional fields of type Object.*

## Structure

`RepositionRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Guid` | `String` | Required | The unique identifier for the goal. Defined by MX. | String getGuid() | setGuid(String guid) |
| `Position` | `int` | Required | The priority of the goal in relation to multiple goals. | int getPosition() | setPosition(int position) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "guid": "GOL-97665947-235c-b213-ca25-8cf0174774f5",
  "position": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

