
# Split Transaction Request Body

*This model accepts additional fields of type Object.*

## Structure

`SplitTransactionRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Transactions` | [`SplitTransactionRequest`](../../doc/models/split-transaction-request.md) | Required | - | SplitTransactionRequest getTransactions() | setTransactions(SplitTransactionRequest transactions) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "transactions": {
    "amount": 61.11,
    "description": "Chevron Gas",
    "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
    "memo": "Chips and Soda",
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

