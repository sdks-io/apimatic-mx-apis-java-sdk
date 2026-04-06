
# Accounts Merge Request

*This model accepts additional fields of type Object.*

## Structure

`AccountsMergeRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountGuids` | `List<String>` | Required | A list of account GUIDs to merge. Must include at least two GUIDs belonging to the same user. | List<String> getAccountGuids() | setAccountGuids(List<String> accountGuids) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_guids": [
    "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
    "ACT-e1b1e9e7-9436-4720-a1b5-f02373433bd4"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

