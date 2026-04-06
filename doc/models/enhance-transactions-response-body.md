
# Enhance Transactions Response Body

*This model accepts additional fields of type Object.*

## Structure

`EnhanceTransactionsResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Transactions` | [`List<EnhanceTransactionResponse>`](../../doc/models/enhance-transaction-response.md) | Optional | - | List<EnhanceTransactionResponse> getTransactions() | setTransactions(List<EnhanceTransactionResponse> transactions) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "transactions": [
    {
      "amount": 157.0,
      "categorized_by": 248,
      "category": "category6",
      "category_guid": "category_guid8",
      "described_by": 168,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "amount": 157.0,
      "categorized_by": 248,
      "category": "category6",
      "category_guid": "category_guid8",
      "described_by": 168,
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

