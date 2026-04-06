
# Transaction Rule Response Body

*This model accepts additional fields of type Object.*

## Structure

`TransactionRuleResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TransactionRule` | [`TransactionRuleResponse`](../../doc/models/transaction-rule-response.md) | Optional | - | TransactionRuleResponse getTransactionRule() | setTransactionRule(TransactionRuleResponse transactionRule) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "transaction_rule": {
    "category_guid": "category_guid4",
    "created_at": "created_at0",
    "description": "description2",
    "guid": "guid6",
    "match_description": "match_description0",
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

