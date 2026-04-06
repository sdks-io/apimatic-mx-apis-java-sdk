
# Oauth Window Response Body

*This model accepts additional fields of type Object.*

## Structure

`OauthWindowResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Member` | [`OauthWindowResponse`](../../doc/models/oauth-window-response.md) | Optional | - | OauthWindowResponse getMember() | setMember(OauthWindowResponse member) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "member": {
    "guid": "guid0",
    "oauth_window_uri": "oauth_window_uri4",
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

