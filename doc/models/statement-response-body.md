
# Statement Response Body

*This model accepts additional fields of type Object.*

## Structure

`StatementResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Statement` | [`StatementResponse`](../../doc/models/statement-response.md) | Optional | - | StatementResponse getStatement() | setStatement(StatementResponse statement) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "statement": {
    "account_guid": "account_guid6",
    "content_hash": "content_hash2",
    "created_at": "created_at8",
    "guid": "guid4",
    "member_guid": "member_guid4",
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

