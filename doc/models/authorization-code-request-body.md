
# Authorization Code Request Body

*This model accepts additional fields of type Object.*

## Structure

`AuthorizationCodeRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AuthorizationCode` | [`AuthorizationCodeRequest`](../../doc/models/authorization-code-request.md) | Optional | - | AuthorizationCodeRequest getAuthorizationCode() | setAuthorizationCode(AuthorizationCodeRequest authorizationCode) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "authorization_code": {
    "scope": "scope4",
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

