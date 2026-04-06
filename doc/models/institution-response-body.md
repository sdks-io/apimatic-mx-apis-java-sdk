
# Institution Response Body

*This model accepts additional fields of type Object.*

## Structure

`InstitutionResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Institution` | [`InstitutionResponse`](../../doc/models/institution-response.md) | Optional | - | InstitutionResponse getInstitution() | setInstitution(InstitutionResponse institution) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "institution": {
    "code": "code8",
    "created_at": "created_at8",
    "forgot_password_url": "forgot_password_url0",
    "forgot_username_url": "forgot_username_url0",
    "guid": "guid4",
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

