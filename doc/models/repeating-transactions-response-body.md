
# Repeating Transactions Response Body

*This model accepts additional fields of type Object.*

## Structure

`RepeatingTransactionsResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RepeatingTransactions` | [`List<RepeatingTransactionResponse>`](../../doc/models/repeating-transaction-response.md) | Optional | - | List<RepeatingTransactionResponse> getRepeatingTransactions() | setRepeatingTransactions(List<RepeatingTransactionResponse> repeatingTransactions) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "repeating_transactions": [
    {
      "account_guid": "account_guid4",
      "amount": 253.8,
      "description": "description8",
      "guid": "guid2",
      "member_guid": "member_guid2",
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

