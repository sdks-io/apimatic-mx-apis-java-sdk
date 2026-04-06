
# Split Transactions Response Body

*This model accepts additional fields of type Object.*

## Structure

`SplitTransactionsResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Transactions` | [`List<TransactionResponse>`](../../doc/models/transaction-response.md) | Optional | - | List<TransactionResponse> getTransactions() | setTransactions(List<TransactionResponse> transactions) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "transactions": [
    {
      "account_guid": "account_guid4",
      "account_id": "account_id0",
      "amount": 157.0,
      "category": "category6",
      "category_guid": "category_guid8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid4",
      "account_id": "account_id0",
      "amount": 157.0,
      "category": "category6",
      "category_guid": "category_guid8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

