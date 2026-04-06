
# User Update Request Body

*This model accepts additional fields of type Object.*

## Structure

`UserUpdateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `User` | [`UserUpdateRequest`](../../doc/models/user-update-request.md) | Optional | - | UserUpdateRequest getUser() | setUser(UserUpdateRequest user) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "user": {
    "email": "email6",
    "id": "id0",
    "is_disabled": false,
    "metadata": "metadata6",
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

