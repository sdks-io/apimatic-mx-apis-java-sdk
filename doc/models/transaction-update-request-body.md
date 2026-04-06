
# Transaction Update Request Body

*This model accepts additional fields of type Object.*

## Structure

`TransactionUpdateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Transaction` | [`TransactionUpdateRequest`](../../doc/models/transaction-update-request.md) | Optional | - | TransactionUpdateRequest getTransaction() | setTransaction(TransactionUpdateRequest transaction) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "transaction": {
    "description": "description8",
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

