
# Accounts Merge Request Body

*This model accepts additional fields of type Object.*

## Structure

`AccountsMergeRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Account` | [`AccountsMergeRequest`](../../doc/models/accounts-merge-request.md) | Optional | - | AccountsMergeRequest getAccount() | setAccount(AccountsMergeRequest account) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account": {
    "account_guids": [
      "account_guids1",
      "account_guids2"
    ],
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

