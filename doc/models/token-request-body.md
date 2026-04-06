
# Token Request Body

*This model accepts additional fields of type Object.*

## Structure

`TokenRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Scope` | [`MemberElements`](../../doc/models/member-elements.md) | Optional | - | MemberElements getScope() | setScope(MemberElements scope) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "scope": {
    "account_guid": "account_guid8",
    "member_guid": "member_guid6",
    "user_guid": "user_guid4",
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

