
# Authorization Code Response Body

*This model accepts additional fields of type Object.*

## Structure

`AuthorizationCodeResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AuthorizationCode` | [`AuthorizationCodeResponse`](../../doc/models/authorization-code-response.md) | Optional | - | AuthorizationCodeResponse getAuthorizationCode() | setAuthorizationCode(AuthorizationCodeResponse authorizationCode) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "authorization_code": {
    "code": "code6",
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

