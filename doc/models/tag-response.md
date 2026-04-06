
# Tag Response

*This model accepts additional fields of type Object.*

## Structure

`TagResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Guid` | `String` | Optional | The unique identifier for the tag. Defined by MX. | String getGuid() | setGuid(String guid) |
| `Name` | `String` | Optional | The name of the tag. | String getName() | setName(String name) |
| `UserGuid` | `String` | Optional | The unique identifier for the user. Defined by MX. | String getUserGuid() | setUserGuid(String userGuid) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "guid": "TAG-aef36e72-6294-4c38-844d-e573e80aed52",
  "name": "MY TAG",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

